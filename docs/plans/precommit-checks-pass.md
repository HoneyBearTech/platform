# Plan: make the repository's pre-commit checks pass

**What the owner asked for:** "ok fix them" (the checks that failed in the first CI run after CI was switched back on).

## What we found

- CI's "Pre-Commit" job runs 13 checks over every file. Seven fail. They had not run for years, so problems built up
  across about 155 files: Windows line endings, spaces at the ends of lines, missing final newlines, one curly
  quote, and uneven indentation in about 60 YAML files.
- One check, ansible-lint, doesn't get as far as the files: the pinned version (6.8.6, from 2022) crashes on
  Python 3.12. An older version can't be made to work on 3.12; the current release works.
- Once the checks can run, they find three files that are broken today and can never have worked:
  - `docker/nginx/docker-compose.yml`: `services:` is indented under `version:`, so the file isn't valid YAML;
  - `ansible/playbooks/docker-containers/docker-atlas-stack.yml`: its 18 "run this other playbook" lines sit inside
    a task list, where Ansible doesn't accept them, and one of them names `docker-overseerr.yml`, but the file is
    called `docker-overseer.yml`;
  - `ansible/playbooks/ufw-webservers.yml`: the same mistake, for its one "run the UFW playbook" line.
- Some files must not be edited by the team: the k3s starter's copies of its workflow files
  (`ansible/k3s/.github/`), and the repository's own workflows. One of those, `.github/workflows/prettier.yml`,
  has two stray spaces on line 21, which the whitespace and YAML checks flag (see "For the owner").

## What we'll change

All in one pull request, as separate commits so each kind of change can be reviewed on its own.

1. **Leave the k3s starter's workflow files out of the checks** (one `exclude:` line in `.pre-commit-config.yaml`
   for `ansible/k3s/.github/`), since the team can't edit them.
   *Check:* nothing under any `.github/` folder changes in the pull request.
2. **Run the automatic fixers** that come with the checks: Windows line endings become Linux ones, spaces at line
   ends go, every file ends with exactly one newline, and one pair of curly quotes in a comment
   in `docker/graylog/config/graylog.conf` becomes straight quotes. About 150 files, whitespace only.
   *Check:* every changed YAML file reads back to exactly the same data as before (one known, harmless exception:
   a tag list in `docker/custom-image/ci/github.yml` gains a final newline); a comparison that ignores whitespace
   shows only the quote change.
3. **Even out the indentation** in about 60 YAML files (compose files, playbooks, Kubernetes files), and fix the
   few other layout errors the YAML check reports (extra spaces after colons, inside brackets, and leading blank
   lines). The repository's YAML rules stay as strict as they are.
   *Check:* every re-indented file reads back to exactly the same data as before; the YAML check passes.
4. **Fix the three broken files** above: move `services:` back to the left in the nginx compose file; in
   `docker-atlas-stack.yml` and `ufw-webservers.yml`, move the "run this other playbook" lines out of the task
   list to the top level (the way `ansible/playbooks/ufw-docker-combined.yml` already does it), and correct the
   misspelt file name.
   *Check:* the YAML check passes; Ansible's task listing (`ansible-playbook --list-tasks`) shows each imported
   playbook as its own play, not as a task.
5. **Bring ansible-lint up to date:** use its current release (v26.11.1), pinned to an exact commit like the other
   checks and told to run on CI's Python (its own default asks for a newer Python than CI has), and add a settings
   file (`.ansible-lint`, added past the repository's ignore rule for hidden files, like the other settings files)
   that:
   - uses its smallest rule set, `min`, which catches playbooks Ansible can't load rather than style (the YAML
     check already covers layout);
   - leaves out the k3s starter (it has its own settings), the cluster test scenarios, an encrypted settings file
     that isn't a playbook, and the root copies of the starter's `site.yml`, `reset.yml` and `reboot.yml` (they
     use roles that live in the starter folder).

   And add `community.docker` to the root `requirements.yml`, the Ansible add-on that the Docker playbooks already
   use but that was never listed.
   *Check:* `pre-commit run --all-files` passes on Python 3.12 (CI's version) with no newer Python available, run
   twice in a row on a fresh copy; ansible-lint's list of checked files shows none from the left-out folders.
6. **Job notes:** `docs/pass-map.md` and `docs/decisions-log.md`.

Nothing in any `.github` folder changes.

## Who's on it

Researcher (done), Engineer, QA, Security Officer, a second security review (the job changes the checks and adds an
Ansible add-on), Auditor.

## For the owner

- `.github/workflows/prettier.yml`, line 21 (the empty line after `statuses: write`) has two spaces on it. The
  team can't edit workflow files, so please delete those two spaces on GitHub. Until then, the whitespace and YAML
  checks fail on that one file, so this pull request's own CI run won't be fully green.

## Risks

- **A large diff** (about 155 files). Almost all of it is whitespace; the checks in steps 2 and 3 prove the data in
  each file is unchanged, and the commits are split so the real changes (steps 4 and 5) are small and easy to read.
- **Two playbooks that couldn't run before now can.** `docker-atlas-stack.yml` now runs all 18 container
  playbooks it lists (including the Overseer one), and `ufw-webservers.yml` now also applies the base UFW playbook.
  Nothing runs automatically; they only run when you start them.
- **ansible-lint's `min` rule set** only catches broken playbooks. Stricter rules (naming, full module names) would
  report about 700 issues today; turning them on is a separate job.
- **The k3s starter's own files** (licence, settings files) get Linux line endings too; their content doesn't
  change.

## Out of scope

- Workflow files, the test job and its runner.
- The style warnings the YAML check prints but doesn't fail on (comments, `---` at the top of files, long lines).
- The `ansible-lint==6.8.6` line in `requirements.txt`: the check uses its own copy, set in
  `.pre-commit-config.yaml`. Moving the Python-side copy is a dependency update for Renovate or a separate job.
- The root copies of `site.yml`, `reset.yml` and `reboot.yml`, and whether they still work from the root folder.
- The host and group names in the inventories and playbooks (a known, separate issue in this public repository).

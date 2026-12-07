# Roadmap

Open maintenance items, found by earlier jobs. Done items move to the [pass map](pass-map.md).

- **Pin the Ansible collections** in `requirements.yml` to releases that support the pinned ansible-core (2.16):
  the newest `community.general` needs 2.19, so `community.general.ufw` and other modules warn or fail.
- **`ansible.cfg` output setting:** the `yaml` callback was removed from `community.general` 12; use the built-in
  default callback with YAML result formatting.
- **Group conditions in `docker-atlas-stack.yml`** fail when the inventory doesn't define the groups they name;
  document the groups the playbook needs, or make the conditions skip safely.
- **`requirements.txt` still pins ansible-lint 6.8.6**, which crashes on Python 3.12 (the pre-commit check uses
  its own, current copy); move it with the other Python dependencies.
- **Stricter ansible-lint:** move from the `min` profile towards `basic` once the style issues are fixed.
- **The test job** (`test.yml`) is switched off: it needs a runner that can start the molecule VMs.
- **Placeholder passwords** in example compose and Kubernetes files, and the privileged Home Assistant example.
- **Host and group names** in the inventories and playbooks of this public repository.

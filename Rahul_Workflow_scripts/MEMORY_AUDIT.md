# Memory audit and redesign

## Findings

- `main.yml` previously stored the complete MariaDB row in `db_record` for every dynamic host. That duplicated the query payload into `hostvars`.
- Both alive playbooks ran against the complete host groups without a `serial` limit. The controller could therefore hold many SSH/WinRM worker processes, module payloads, and fact results at once.
- `setup` used its broad default fact collection. The resulting fact tree was retained for every host even though the report needs only a small subset of facts.
- `consolidate.yml` created a second full `consolidated_results` list by copying each host record and then registered the result of every `lineinfile` invocation in `csv_file`.

## Redesign

- `add_host` keeps only report fields from each database row.
- The full `query_result` is overwritten after dynamic inventory creation.
- Linux and Windows checks use `serial: 25` by default. Override `alive_serial` with an extra variable for a controller-specific limit.
- Fact gathering uses the `min` subset.
- Consolidation writes each host directly to the CSV and does not build or register a result list.

## Expected memory behavior

The old path had several overlapping O(hosts) collections and O(hosts x concurrency) active execution state. The redesigned path still requires O(hosts) Ansible inventory/hostvars, but removes the full-row and consolidated-list duplicates and bounds active remote execution to `alive_serial` hosts.

## Validation limits

The workspace does not contain Ansible, the referenced `vars/default.yml`, or the MariaDB task dependency, so a live `ansible-playbook --syntax-check` or controlled execution was not possible here. A deployment-side test should verify that the minimal fact subset provides `ansible_uptime_seconds` on Linux and `ansible_lastboot` on Windows; if either is absent in the installed Ansible version, replace that fact with a targeted command rather than restoring full fact gathering.

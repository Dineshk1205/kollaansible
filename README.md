# cephansible

Playbooks run from Ascender. Hosts come from the Foreman inventory, grouped by the Foreman host-group parameter `role`
(`ceph`, `control`, `compute`, `deploy`). No hostnames, IPs or NIC names are hard-coded.

| Playbook | Runs on | What it does |
|---|---|---|
| `ceph.yml` | `ceph` | Builds a Ceph cluster with cephadm, and adds any new host in the group on later runs |
| `ceph-openstack.yml` | `ceph`, `deploy` | Creates the OpenStack pools and users, and writes ceph.conf and keyrings to `/etc/kolla/config` on the deploy host |
| `kolla.yml` | `deploy`, `control`, `compute` | Installs Kolla-Ansible on the deploy host, writes globals.yml and the inventory, and deploys OpenStack |

Run them in that order.

## Variables (set in the Ascender job template or survey)

- `ceph.yml`: `dashboard_password` (required). Optional: `ceph_release`, `ceph_ip`, `ceph_mon_count`, `ceph_mgr_count`.
- `kolla.yml`: `kolla_internal_vip_address` (required, a free IP on the management network). Optional: `kolla_branch`,
  `kolla_external_interface` (auto-detected as the NIC with no IP), `kolla_action` (`deploy`, `prechecks`, `reconfigure`, `pull`).

Secrets are never stored here. Passwords come from surveys, SSH keys from Ascender credentials, and Kolla's
`passwords.yml` stays on the deploy host.

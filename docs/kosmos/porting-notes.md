# Kosmos porting notes: DeepOps 26.07 branch

Branch `deepops-26.07` rebuilds this fork as **NVIDIA DeepOps tag 26.07 plus a
small set of overlay commits**. The overlay ports what is on `master` (fork
point: DeepOps 23.08, commit d248b658). Contents:

- **Before the first run**: the test recipe.
- **Check-run results**: what each `--check --diff` run showed, per date and node.
- **Running playbooks from teuwen-ansible**: how ssh authentication works
  (Kerberos, not keys), ticket expiry, `-K` for sudo.
- **1. Conscious deviations from master**: every place where the branch
  deliberately differs from `master`, why, and the commit. Other admins can
  review each row and flip it back if they disagree.
- **2. Things to address after the port**: problems and oddities found while
  porting that were left as they are on master, by priority.

Rule used while porting: port `master` as is. Deviate only with a stated
reason, and record it here. Design changes that nobody has asked for are
not applied; they go into section 2.

**Status (2026-09-08):** port complete. env-26.07 built, syntax checks
pass, `--check --diff` done on all compute nodes except gaia for the
non-Slurm playbooks (see "Check-run results"), rendered slurm.conf matches
the live one. **Admin login to kosmos works again (2026-09-08, fixed by
IT), with Kerberos**, so `slurm.yml` is no longer blocked. atlas is in the
realm too (2026-10-07): playbooks need `-K` (sudo), not `-k`. gaia's
open-files problem is bypassed by gathering only
the `min` fact subset (096cc2ec). Decided: docker pinned to 28.3
(deviation 13), motd landscape task removed, nvtop pinned to 3.3.2
(deviation 15), landscape-sysinfo replaced by a shell script in the motd
role (deviation 17, 2026-09-16), apptainer pinned to 1.5.4 on the compute
nodes (deviation 22, 2026-09-30). Still pending with the admins: herakles driver
metapackages/reboot, podman-docker on herakles. Everything on
`master` up to e812a659 has been ported, dropped with a row below, or
superseded upstream.

**Status (2026-09-30):** the maintenance from 2026-10-05 is a clean reinstall
of the twelve hosts on Ubuntu 24.04.5 with the HWE 7.0 kernel and a fresh
Slurm 26.05.4 install with a new accounting database, not an in-place
upgrade. carlos, plato, mariecurie and schrodinger are gone. Branch
`reinstall-prep` prepares for it (deviations 23-36, 25 upstream commits
cherry-picked); the order of work is in `docs/kosmos/reinstall-runbook.md`.
Check-run results below were taken on the 22.04 install and describe it.

## Before the first run

Do these in order, on teuwen-ansible. Steps 1 and 2 are done (2026-09-04).

1. Build the 26.07 environment next to the shared one, without touching
   `/opt/kosmos-cluster/env` (ansible-core 2.16, in use by the other admins):
   `VENV_DIR=/opt/kosmos-cluster/env-26.07 bash scripts/setup.sh`. This gives
   ansible 10.7 / core 2.17 and installs the 26.07 Galaxy roles and
   collections into `roles/galaxy` and `collections` (both gitignored; the
   old `roles/galaxy` from 23.08 is not compatible). Roles and collections
   both come from `roles/requirements.yml`; there is no
   `collections/requirements.yml` in 26.07. Use `bash scripts/setup.sh`, not
   `./scripts/setup.sh`: the shebang is `bash --init-file`, so executing it
   directly leaves you in a new interactive shell. Two harmless messages:
   "Package(s) not found: ansible" (the version check on an empty venv) and
   the fact-cache warning below. The script also appends a `source .../activate`
   line to your `.bashrc`.
2. `source /opt/kosmos-cluster/env-26.07/bin/activate` for everything below.
   Every other admin: follow the setup block at the top of the README (own
   clone, activate this venv, `ansible-galaxy install -r roles/requirements.yml`,
   which installs both roles and collections into the paths from
   `ansible.cfg`). Nobody runs `scripts/setup.sh` on teuwen-ansible except to
   deliberately rebuild the shared venv: it pip-installs into that venv, needs
   sudo for apt, and re-downloads the Galaxy content with `--force`. Plays
   that load site `slurm-cluster` group_vars need `KOSMOS_SLURM_SECRETS_FILE`
   (see `docs/kosmos/slurm-secrets.md`).
3. Fix the default partition (section 2, "Urgent"). Done: `rtx2080ti`.
4. herakles: included in the tests as a normal node (decided 2026-09-04;
   see section 2, "Site config" for what a real run would change on it).
5. `ansible-playbook playbooks/slurm-cluster.yml --syntax-check`.
6. `ansible-playbook -K --check --diff --limit atlas,kosmos,herakles playbooks/slurm-cluster/slurm.yml`
   (`-K` for sudo; ssh is Kerberos, including atlas since 2026-10-07).
   Was blocked 2026-09-04
   because kosmos refused admin accounts; **unblocked 2026-09-08**, see
   "Running playbooks from teuwen-ansible". Include atlas: with
   `slurm_conf_symlink: true` slurm.conf is rendered only there, into
   `/sw/.slurm`; compute nodes get a symlink, so a compute-only run shows
   the other role-managed files but not slurm.conf. While it was blocked,
   `docs/kosmos/render-slurm-conf.yml` (done 2026-09-04) rendered the
   template locally from the compute nodes' custom facts (Kerberos only, no
   atlas/kosmos) for a diff against `/sw/.slurm/slurm.conf`; it remains
   useful for checking a config change before a run. See "Check-run
   results".
6b. While slurm.yml is blocked, `--check --diff` the playbooks the top-level
   playbook imports that do not need atlas or kosmos, limited to compute
   nodes (`--limit gaia,herakles` first, then all of `slurm-node`):
   `nvidia-software/nvidia-driver.yml` (must report no change with the
   per-host pins), `generic/software.yml`, `generic/chrony-client.yml`,
   `slurm-cluster/nhc.yml`, `nvidia-software/nvidia-dcgm.yml`,
   `generic/rsyslog-client.yml`, `slurm-cluster/prometheus-node-exporter.yml`,
   `slurm-cluster/nvidia-dcgm-exporter.yml`. These are where the 26.07 roles
   differ most from 23.08. Pass all playbooks to one `ansible-playbook`
   invocation so `-K` asks once. gaia may fail at fact gathering (section 2,
   "Fact gathering fails ..."); use herakles and eudoxus first.
7. Only then consider a real run, playbook by playbook, starting with the
   ones that are idempotent on the current nodes (motd, nvtop, create_mounts).

## Running playbooks from teuwen-ansible

Checked on 2026-09-04 from kosmas-ans's account; other admins should see the
same, but verify with `klist` and `ssh -v <node> true` if in doubt.

**ssh to the nodes uses Kerberos, not keys.** teuwen-ansible and the nodes
are joined to the `RHPC.NKI.NL` realm (sssd). Logging in gives you a ticket
(`klist`), and ssh authenticates with it over GSSAPI (`ssh -v gaia true`
shows `Authenticated to gaia using "gssapi-with-mic"`). Ansible runs the
same ssh, so it connects the same way: an ad-hoc `ansible gaia,herakles -m
ping` succeeds with no key file and no `-k`, including atlas (joined
2026-10-07). Nobody needs to generate or
distribute ssh keys for the cluster hosts, and every admin keeps their own
identity for free.

- **Tickets expire after about a day** (see the `krbtgt` line in `klist`).
  Interactive ssh then silently falls back to a password prompt; Ansible
  cannot answer one and fails with "Permission denied (publickey,gssapi...)"
  on every host. Run `kinit` and retry.
- **No `~/.ssh` needed on teuwen-ansible.** Upstream's `ansible.cfg` put
  the ssh control sockets in `~/.ssh/ansible-...`, which does not exist on a
  fresh account (homes on teuwen-ansible are local, not the NFS home the
  nodes share, and Ansible never writes `known_hosts` there). Plain ssh
  worked, the playbook did not. Likely cause of the "ssh works but the
  playbook cannot connect" seen on 2026-09-03 (not confirmed from the error
  text; the directory appeared when an `ssh-keygen` created it). Fixed on
  this branch by dropping the override (deviation 0c): sockets now go to
  `~/.ansible/cp`, which Ansible creates itself. No key pair is needed either
  (the one upstream play that wanted a `.pub` file is off, see below).
- **atlas is in the realm (2026-10-07).** Until then it had no
  `host/atlas.rhpc.nki.nl` principal (`kvno` failed, ssh fell through to
  a password, playbooks needed `-k`). It uses GSSAPI like kosmos and the
  compute nodes; playbooks that include atlas need only `-K`. A newly
  imaged host can lack a principal again until IT enrols
  `host/<hostname>.rhpc.nki.nl` and a keytab: `kvno host/<hostname>.rhpc.nki.nl`
  then `-k` for that host only.
- **kosmos: fixed 2026-09-08.** From 2026-09-04 until then kosmos refused
  admin `-ans` accounts altogether (PAM denied the account with password
  and Kerberos alike; regular users got in), which blocked `slurm.yml`
  because that playbook used to gather facts from every inventory host.
  Central IT restored access; Kerberos ssh to kosmos now works like on
  the compute nodes (`ssh -o PreferredAuthentications=gssapi-with-mic
  kosmos true` authenticates, and `klist` shows a
  `host/kosmos.rhpc.nki.nl` ticket). The earlier note that kosmos
  "rejects the ticket" was this same outage, not a Kerberos problem:
  kosmos does not need `-k`. Fact gathering no longer targets kosmos.
- **Sudo on the nodes needs a password**: always `-K`.
- **Adding a compute node** (inventory already lists it under `[all]`,
  `[slurm-node]`, one `[partition_*]`, and `[scratch-node]` if it has a
  local disk): `ansible-playbook -K playbooks/slurm-cluster.yml -l
  <newnode>,slurm-master`. `--limit` applies to every imported play, so
  without `slurm-master` (or `atlas`) the controller play is skipped and
  `slurm.conf` is not updated; slurmd then fails with "Unable to determine
  this slurmd's NodeName". The gatherer on atlas still SSHes every
  `slurm-node`, so the rest of the cluster must be up. Do not use
  `slurm_nodes_allow_unreachable` here (reinstall batches only): it would
  omit unreachable NodeNames. `--flush-cache` on a reimaged host.
- Node home directories are NFS from rhea, shared by all nodes; an
  `authorized_keys` entry made on one node applies to all of them. Your home
  on teuwen-ansible is separate.

**Two upstream places that assume keys; both need a decision:**

- `playbooks/slurm-cluster/slurm.yml`, second play, "Add SSH public key to
  root user authorized keys": upstream puts the running admin's public key
  (default `~/.ssh/id_rsa.pub`) into root's `authorized_keys` on every
  compute node, so every admin who runs the Slurm playbook gets passwordless
  root ssh everywhere, and the play fails when the file does not exist.
  **Off on this branch** (deviation 12, `slurm_add_root_ssh_key: false`).
  Nothing needs it: no playbook logs in as root, and pam_slurm_adopt does not
  block admins because their groups are in `/etc/localgroups`.
- `playbooks/bootstrap/bootstrap-ssh.yml` installs the admin's key on all
  hosts so that `-k` is not needed. With Kerberos that is redundant; keep
  it disabled (it is, see section 2).

**Environments on teuwen-ansible (until the branch is merged):**
`/opt/kosmos-cluster/env` (ansible-core 2.16, master, other admins) and
`/opt/kosmos-cluster/env-26.07` (ansible-core 2.17, this branch). Both stay
until the merge; then the old one goes. The root disk of teuwen-ansible was
95 % full (1.6 GB free) on 2026-09-04.

**Setup decision (2026-09-08):** only the venv is shared. There is no shared
checkout; each admin works from a private clone, pulls before running
playbooks, and submits changes as pull requests. Galaxy roles and collections
stay out of git (vendoring the 44 MB was considered and rejected);
`roles/requirements.yml` pins every version and is the lock file, and each
clone installs them once with the command in the README. Verified
2026-09-08: README steps, `kinit`, ad-hoc ping of all compute nodes, and
`prometheus-node-exporter.yml` in check mode on eudoxus with
`-e '{"docker_install": false}'` (facts served from the per-user cache on
the second run).

## Check-run results

### 2026-09-04, herakles and eudoxus, `--check --diff`, env-26.07

Nine playbooks in one invocation (nvtop, motd, mount_scratch_disks,
nvidia-driver, software, chrony-client, rsyslog-client, nhc, nvidia-dcgm);
the run stopped at nvidia-dcgm on herakles, so prometheus-node-exporter and
nvidia-dcgm-exporter are still untested. Log: `~kosmas-ans/check-all.log`.
No playbook failed for a reason related to the port. What a real run would
change:

- **No change (good):** rsyslog-client on both; nvidia-driver, chrony and
  nvidia-dcgm on eudoxus (the per-host driver pins do what deviation 11
  says). mount_scratch_disks reported no change, but its `exportfs`/`mount -a`
  command tasks are skipped in check mode, so that says nothing yet.
- **nvtop, both nodes:** the git clone reports a change (unpinned HEAD,
  section 2). Build steps skipped in check mode.
- **motd, both nodes:** the role would overwrite Ubuntu's current
  `50-landscape-sysinfo` (a symlink to the caching wrapper) with its own
  older copy. Same on gaia (section 2). Recommendation: drop that task from
  `roles/motd`; only `00-header` is site content.
- **nvidia-driver, herakles: would reboot the node.** herakles was
  hand-driven with the `nvidia-driver-580-server` metapackage (a
  `nvidia-driver-570-server` metapackage is still installed next to it);
  the role's package list is `nvidia-headless-580-server`,
  `nvidia-headless-no-dkms-580-server`, `nvidia-utils-580-server`,
  `nvidia-kernel-source-580-server`. The two headless metapackages are
  missing ("0 upgraded, 2 newly installed", no driver change), the role
  would also create an empty `/etc/modprobe.d/nvidia.conf`, and because
  packages changed it triggers its reboot task
  (`nvidia_driver_skip_reboot: no`). Before the first real driver run on
  herakles either install the two metapackages by hand or run with
  `-e nvidia_driver_skip_reboot=yes`, then verify with a check run that the
  role is idle.
- **software, both nodes:** `dcmtk` (in `software_extra_packages`) is not
  installed on either node; herakles also lacks `linux-tools-generic`. So
  software.yml has not run since dcmtk was added. Harmless to apply.
- **chrony-client, herakles:** still on Ubuntu's stock `chrony.conf`
  (`ntp.ubuntu.com` pools); the role would switch it to the site template
  (`0-3.pool.ntp.org` from `chrony_config_server`, `makestep 10 3`) and
  restart chrony, which is what eudoxus already runs. Fine, unless the
  admins prefer an NKI-internal NTP server, in which case set
  `chrony_config_server` first.
- **nhc, herakles:** full first install (deepops.nhc checks, nhc.conf,
  sysconfig with `NHC_RM=slurm`), which is the intended state (section 2).
  **nhc, eudoxus:** `nhc.conf` changes by 1 MB in the `check_hw_physmem`
  bounds (26.07 template rounding) and the commented-out `check_hw_eth`
  lines are reordered and gain the docker bridge. Cosmetic.
- **nvidia-dcgm, herakles: check-mode artifact, not a bug.** The role
  "installs" the CUDA keyring .deb (check mode does not really add the apt
  source), so the following `apt install datacenter-gpu-manager` finds no
  such package. A real run installs `datacenter-gpu-manager` 1:3.3.9, the
  same as on gaia (checked with `apt-cache policy` there). To get past it in
  check mode, install the keyring on herakles by hand first, or accept the
  failure and run the exporter playbooks separately.

### 2026-09-04, herakles and eudoxus, exporters (`--check --diff`)

`prometheus-node-exporter.yml` and `nvidia-dcgm-exporter.yml` both start by
importing `container/docker.yml` (kubespray's docker role), and both nodes
failed there, so the exporter roles themselves are still untested in check
mode. To skip docker, pass a real boolean: `-e '{"docker_install": false}'`.
`-e docker_install=no` does NOT work: it arrives as the string "no", which
the playbook's `when: docker_install | default('yes')` treats as true
(verified locally). Log:
`~kosmas-ans/check-exporters.log`.

- **herakles:** check-mode artifact, same pattern as DCGM: the docker apt
  source is only virtually added, so `containerd.io` is "not available".
- **eudoxus, and every other docker node: a real run upgrades docker.**
  All nine docker nodes run `docker-ce 5:26.1.2` and `containerd.io 1.6.28-2`,
  held with `apt-mark hold` (the kubespray role holds them after install).
  Site config does not pin a version (neither did master), so the 26.07
  kubespray default applies: `docker_version: '28.3'` (28.3.3) and
  `containerd.io 1.6.32`. In check mode apt refuses to touch held packages;
  in a real run the role removes the hold first and the upgrade goes
  through, restarting docker and with it the exporter containers on the
  nodes that run them. Jobs do not use docker (enroot/apptainer), so the
  impact is the monitoring restart, but it is a version change on every
  node. **Decided 2026-09-08: pin to 28.3** (deviation 13). Site config now
  sets `docker_version: '28.3'` and `docker_containerd_version: '1.6.32'`,
  so the version follows site config instead of whatever the next kubespray
  bump defaults to. Two corrections to the earlier note: the variable the
  docker role reads is `docker_containerd_version` (default 1.6.32), not
  `containerd_version`, which belongs to the containerd-as-runtime path and
  would have done nothing; and `1.6.28` *is* still in kubespray 2.31's table
  (`container-engine/docker/vars/ubuntu.yml`), so pinning the running
  versions was available. 28.3 was chosen deliberately, to sit on a
  supported release rather than to minimise the diff.
- Side observation from the same survey: on the A6000, A100 and RTX nodes
  the whole CUDA, driver and DCGM stack is on `apt-mark hold` (dozens of
  packages), on gaia only docker, on herakles only leftover 550-series
  packages. Whoever holds packages by hand should know the driver role
  installs with apt and would fail or be blocked by holds on a branch change.

### 2026-09-04, slurm.conf rendered locally vs the live `/sw/.slurm/slurm.conf`

`docs/kosmos/render-slurm-conf.yml` with env-26.07, facts from all ten
compute nodes. The live file was rendered by master on 2025-12-08. Every
difference is expected:

- `KillWait=30` -> `120` (deviation 3; back to 30 since 2026-10-01).
- carlos, plato, schrodinger, mariecurie node lines gone; partitions
  `rtx2080ti_sm` and `p6000` gone; `rtx2080ti` becomes `Default=YES`
  (phase-out commit e812a659 plus the default-partition fix, section 2).
- `RealMemory` for aristarchus 980306 -> 980304 and gaia 489970 -> 489957:
  the custom memory fact reports the current `MemTotal`, which moves by a
  few MB across kernel updates. Harmless (lower than before, so slurmd
  still accepts it).
- gaia gains `Procs=128`: the topology fact now reports it, the 2025 render
  predates that.
- Trailing whitespace on the blank line after the node list.

Everything else, including `ClusterName=kosmos`, every other node line,
the prolog/epilog, cgroup and health-check settings, is byte-identical.
This is the strongest evidence so far that the ported Slurm role and site
config reproduce the running cluster.

### 2026-09-04, all compute nodes except gaia, `--check --diff`

Nine nodes (`--limit 'slurm-node:!gaia'`), twelve playbooks requested; the
invocation stopped after nvidia-dcgm because of the herakles check-mode
artifact, so prometheus-node-exporter, nvidia-dcgm-exporter and apptainer
did not run on any node. (When one host fails in a playbook,
`ansible-playbook a.yml b.yml ...` does not start the following playbooks
for anyone. Keep nvidia-dcgm out of a combined check run until herakles has
the CUDA keyring.) Log: `~kosmas-ans/check-allnodes.log`. Findings, beyond
what the two-node run already showed:

- **Only herakles differs.** On the other eight nodes the driver, chrony,
  rsyslog, DCGM and mount playbooks are idle. In particular the 550 pins on
  alanturing, hamilton, roentgen and the 580 branch elsewhere produce no
  driver change anywhere (deviation 11 confirmed on every node).
- **Same on every node:** nvtop clone (unpinned), motd overwriting
  `50-landscape-sysinfo`, `dcmtk` missing (software.yml never ran with it),
  `nhc.conf` cosmetic changes (2 to 9 lines: `check_hw_physmem` rounding
  and reordered/added commented `check_hw_eth` lines).
- herakles: as in the two-node run (driver metapackages + reboot, first
  chrony, first NHC, DCGM artifact, also `linux-tools-generic`).

Still untested in check mode: the exporter roles, apptainer.yml, and
everything that needs atlas or kosmos. Command for the exporters and
apptainer:

```
ansible-playbook -K --check --diff --limit 'slurm-node:!gaia' \
  -e '{"docker_install": false}' \
  playbooks/slurm-cluster/prometheus-node-exporter.yml \
  playbooks/slurm-cluster/nvidia-dcgm-exporter.yml \
  playbooks/container/apptainer.yml
```

### 2026-09-08, atlas, kosmos and herakles, `slurm.yml` (`--check --diff`)

First run of the Slurm playbook from the branch (recipe step 6), after
kosmos access was restored. `ansible-playbook -kK --check --diff --limit
atlas,kosmos,herakles playbooks/slurm-cluster/slurm.yml`. No failures, no
unreachable hosts; 13 minutes, 32k log lines. Log:
`~kosmas-ans/check-slurm.log`. Findings, most important first:

- **A real run would replace the munge key, and only on the hosts in the
  run. Do not run `slurm.yml` for real on this branch before the
  secrets file (`docs/kosmos/slurm-secrets.md`) is rolled out on all
  twelve hosts in one run, on 2026-10-05.** The key is
  `slurm_password | password_hash('sha512', slurm_cluster_name)`. With the
  old env (ansible-core 2.16, no passlib) that gives the Python `crypt`
  form, 5000 rounds, `$6$kosmos$...`, which is the key on the nodes today
  (reproduced locally, byte for byte, from the placeholder password).
  env-26.07 has passlib 1.7.4 (upstream added it to `scripts/setup.sh` in
  February 2026, 7f3c71c6) and ansible-core 2.17 prefers it, so the same
  password now hashes to `$6$rounds=656000$kosmos$...`: a different key.
  The check shows the change on all three hosts. A limited real run would
  restart munge with the new key on those hosts and cut them off from the
  rest. Consequences for the secrets rollout: every host in one run, all
  from env-26.07 (two envs would produce two keys from the same password).
  Side findings: the current key derives from the public upstream
  placeholder, so anyone with the DeepOps repo can compute it (another
  reason to replace it); `playbooks/utilities/user-password.yml` uses the
  same filter and will produce different hashes from the new env too
  (harmless: a password hash only has to verify, not match an old one).
  Not fixed: `rounds=5000` in the template would reproduce today's key,
  but the key changes with the new `slurm_password` anyway (decided 2026-09-08).
- **A real run would reboot every compute node.** `roles/slurm/tasks/compute.yml`
  adds `GRUB_CMDLINE_LINUX="${GRUB_CMDLINE_LINUX} cgroup_enable=memory swapaccount=1"`
  to `/etc/default/grub` with `lineinfile` (no regexp: the exact line must
  exist), then runs `update-grub` and `reboot` when the line was added.
  All ten compute nodes instead carry the expanded form,
  `GRUB_CMDLINE_LINUX="pci=realloc=off cgroup_enable=memory swapaccount=1"`,
  twice, and not the role's line (checked on every node 2026-09-08). The
  kernel already runs with these options, so the reboot would change
  nothing, but it would hit nodes with running jobs. Task unchanged since
  23.08 and on master; someone rewrote the file by hand after
  provisioning. Fix deferred to the maintenance day, see "Maintenance day
  2026-10-05" in section 2. **Correction (2026-09-30):** gaia (a compute
  node) boots with `cgroup_enable=memory swapaccount=1` and `iommu=pt` but
  no `pci=realloc=off`, so the option is on the GPU nodes, not on all ten.
  **Correction (2026-10-05, pre-reinstall snapshot):** only herakles has
  `pci=realloc=off`, in `/etc/default/grub` and in `/proc/cmdline`; the
  other eight GPU nodes boot with the cgroup options alone, and aristarchus
  also has `iommu=pt` (`GRUB_CMDLINE_LINUX_DEFAULT`, like gaia). The
  2026-09-08 check was wrong. `kernel_cmdline_gpu` is now empty by default
  and set in `config/host_vars/herakles`; `iommu=pt` is in
  `config/host_vars/aristarchus`.
  On the reinstall `playbooks/generic/kernel.yml` writes the command line
  and the role's exact cgroup line (deviation 24), so the role's task finds
  it and never reboots a node mid-play.
- **Check-mode artifacts, not real changes:** thirty thousand of the log
  lines are the role "uninstalling" and preparing to rebuild hwloc, pmix
  and Slurm on all three hosts (remove build trees under
  `/opt/kosmos-cluster/build`, remove `/usr/local/lib/slurm`, stop all
  Slurm services). The version-check commands (`slurmd --version`,
  `hwloc-info --version`, ...) are skipped in check mode, so the "already
  installed" shortcut never fires; same mechanism as in the NHC role. All
  three hosts run Slurm 23.02.4 with hwloc and pmix built under
  `/opt/kosmos-cluster` (verified on kosmos and herakles), so a real run
  builds nothing. What a real run does do, by upstream design and on
  master too: the "configure slurm.conf on all nodes" play runs the
  misc-node tasks on every host, which stop and disable slurmctld, slurmd
  and slurmdbd; the controller and compute plays then restart and re-enable
  them. So a full `slurm.yml` run always restarts slurmctld and slurmdbd on
  atlas and slurmd on every node in the run.
- **slurm.conf** (rendered on atlas into `/sw/.slurm`, and the same diff on
  `/etc/slurm/slurm.conf` of all three hosts): `KillWait` 30 to 120 (back to 30 since 2026-10-01)
  (deviation 3); the four phased-out NodeName lines gone; partition table
  in the order of `partition_settings` (deviation 14); aristarchus
  RealMemory 980306 to 980304 and gaia 489970 to 489957 (custom memory
  fact, 95 % of MemTotal, drifts a few MB across boots); gaia's line gains
  `Procs=128`, which the 2025-12 render lacked. Nothing else.
- **herakles, first-run changes:** `pam_systemd.so` commented out in
  `/etc/pam.d/common-session` (pam_slurm_adopt requirement, done on the
  other nodes long ago); `/etc/localusers` and its backup rewritten;
  `epilog.d/50-exclusive-gpu` updated to the 26.07 version (`nvidia-smi
  pmon` parsing); `linux-tools-5.15.0-191-generic` installed.
- **kosmos:** the distro `libhwloc-dev` and `libpmix-dev` would be removed
  (the role removes them before using its own builds; unconditional on
  Ubuntu). Header packages only.
- **All three:** recursive `chmod 0755` of `/opt/kosmos-cluster` ("fix
  deepops dir permissions", upstream, always reports changed in check
  mode).
- `/etc/localusers` is templated from `SUDO_USER`, so it names whoever
  ran the playbook last (joren-ans today, kosmas-ans after a run). It is
  the pam_listfile of users allowed to ssh without a job; admins are
  covered by `/etc/localgroups` regardless, so this is cosmetic.
- Why 13 minutes for three hosts: check mode diffs every file of the build
  trees it pretends to delete, and the recursive chmod walks the same
  trees; both on three hosts. Expect a full twelve-host check run to take
  proportionally longer; a real run has neither.

## 1. Conscious deviations from master

| # | Where | Branch does | Master does | Why | Commit |
|---|-------|-------------|-------------|-----|--------|
| 0a | `ansible.cfg` | `pipelining = True` (upstream) | `pipelining = False` (EricMarcus-ai, 2024-06-03, "Disable ansible pipelining", no reason given) | Pipelining halves the SSH round-trips per task. It only fails when sudo enforces `requiretty`, which the nodes do not (checked on gaia). Flip: set `pipelining = False` | (not applied, branch keeps upstream) |
| 0b | `ansible.cfg` | no `[galaxy]` section (upstream) | `[galaxy] server = https://old-galaxy.ansible.com/` (Musab, 2023-11-02) | Temporary workaround from the late-2023 Galaxy migration; the host no longer serves content and 26.07 requirements resolve on galaxy.ansible.com. Flip: re-add the section | (not applied, branch keeps upstream) |
| 0d | `ansible.cfg` | `/var/tmp/ansible_cache` (same as upstream; per-user `~/.ansible/fact_cache` from 2026-09-08 reverted 2026-09-30) | `/var/tmp/ansible_cache` | On 2026-09-08 the directory was `root:teu-ansible` mode 0700, which disabled the jsonfile cache for every admin. It is now `770` `root:teuwen-sudoers` (checked 2026-09-30). Flush with `--flush-cache` after an OS reinstall so 22.04 facts are not reused for a day. | 2026-09-30 |
| 0c | `ansible.cfg` | no `control_path` override: ssh control sockets go to Ansible's default `~/.ansible/cp`, which Ansible creates itself | upstream (since the 2018 initial commit, no reason given): `control_path = ~/.ssh/ansible-%%r@%%h:%%p` | With the upstream setting Ansible fails on a fresh account until `~/.ssh` exists, and nothing creates it (`UserKnownHostsFile=/dev/null` in the same file means ssh never writes `known_hosts` there either). Bit kosmas-ans on 2026-09-03. Where the sockets live makes no functional difference. Flip: restore the line and `mkdir -m 700 ~/.ssh` | chunk 7 |
| 0e | `ansible.cfg` | `interpreter_python = /usr/bin/python3` | upstream (Adam Tetelman, 2021-12-10) and master: `ansible_python_interpreter = /usr/bin/python3` under `[defaults]` | The upstream line is a no-op: `ansible_python_interpreter` is an inventory variable, not an ansible.cfg key, so Ansible ignored it (`ansible-config dump` showed `INTERPRETER_PYTHON` at its default `auto`) and fell back to discovery, printing the "discovered Python interpreter at /usr/bin/python3.10 ... future installation of another Python interpreter could change the meaning of that path" warning for every host. `interpreter_python` is the real key. Verified 2026-09-08: all ten compute nodes resolve `/usr/bin/python3` to python3.10, and an ad-hoc ping of hamilton no longer warns. Flip: restore the old line (and the warning) | 2026-09-08 |
| 0f | `ansible.cfg` | `gather_subset = min` | unset (Ansible default `all`) | Cache-miss implicit gather ran `all` (gaia udevadm / Errno 24). `min` covers pkg/OS; GPU/CPU/memory are `ansible_local`. Explicit `setup:` and ad-hoc `-m setup` still default to `all` unless the task/module args say otherwise. Flip: delete the line | 2026-09-30 |
| 1 | `scripts/setup.sh` | venv default `/opt/kosmos-cluster/env` | venv in `./env` (upstream default) | Shared venv on teuwen-ansible, one Ansible for all admins; clones are per admin (decided 2026-09-08, see "Setup decision") | b084b7f1 |
| 1b | `.github/workflows/setup.yml` | activates `/opt/kosmos-cluster/env` | upstream activates `/opt/deepops/env` (master still has the 23.08 workflows) | Follows deviation 1; the CI job failed on every push until the path matched. Flip together with deviation 1 | chunk 6 |
| 2 | `roles/{slurm,nhc,nvidia-dcgm-exporter,nginx-docker-registry-cache,standalone-container-registry,pyxis}/defaults/main.yml` | untouched upstream files | overrides build/config paths to `/opt/kosmos-cluster/...`, `slurm_cluster_name: kosmos`, `standalone_container_registry_name: kosmos-registry`, `slurm_pyxis_version: 0.19.0` | Site values belong in `config/group_vars`, not in vendored roles. All of them are now set in `config/group_vars/{all,slurm-cluster}.yml`, derived from `deepops_dir` | c9d86ffc, chunk 5b |
| 3 | `roles/slurm/templates/etc/slurm/slurm.conf` | `KillWait=30`, as master (upstream 26.07 has 120) | `KillWait=30` | Upstream raised it to 120 in Sept 2024 for more graceful job termination; the branch carried that until 2026-10-01, then went back to 30, Slurm's default and the live value: only jobs that catch SIGTERM gain from the longer grace time, and a node stays busy up to 90 s longer after each timed-out job. Not to be confused with `UnkillableStepTimeOut=180` (raised from 120 by Daan, 66de5892, 2024-07-09), which is kept. Flip: set `KillWait=120` in the template | c9d86ffc, reverted 2026-10-01 |
| 4 | `playbooks/slurm-cluster/slurm.yml` | keeps `roles: [facts]` in the first play, in addition to the fact-gathering pre_task | removed the role, keeps only the pre_task | The role installs the custom fact scripts (`topology`, `memory`, `gpus`) that slurm.conf needs. Master relies on other playbooks having installed them. On existing nodes the role is a no-op (scripts unchanged since 23.08). Flip: delete the `roles:` block | 00ae45d2 |
| 5 | `roles/spack.environment`, `playbooks/slurm-cluster/spack-modules.yml`, `roles/spack/defaults/main.yml` | untouched upstream (no spack.environment role, upstream spack-modules.yml, upstream spack pin v1.2.0) | adds a role that installs Spack profile scripts on all hosts plus zsh support, a play for it in spack-modules.yml, and pins spack v0.20.2 with gcc/gfortran deps (EricMarcus-ai and joren, June 2024) | Spack was never rolled out: `/sw` (shared NFS) has no spack directory, no node has `/etc/profile.d/z00_spack.*`, `spack` is not on the path, and `slurm_install_spack` is `false` in config so the play never runs. Confirmed with the admin that nobody uses Spack. Flip: `git checkout master -- roles/spack.environment playbooks/slurm-cluster/spack-modules.yml` and set `spack_version`/`spack_ubuntu_deps` in group_vars (upstream already has gcc/gfortran) | (not applied, chunk 4d) |
| 6 | `config/group_vars/{all,slurm-cluster}.yml`, `config/host_vars/atlas` | no Singularity at all: upstream retired the Singularity wrapper (4572599d, cherry-picked 2026-09-30) and the site `slurm_cluster_install_singularity`, `singularity_conf_path`, `bind_paths` and golang variables went with it | `slurm_cluster_install_singularity: yes` | Apptainer replaced Singularity on the nodes (chunk 4c, deviation 22); upstream's playbook was already broken in 26.07. Flip: none (the playbook no longer exists upstream) | chunk 5b, 2026-09-30 |
| 7 | `config/group_vars/slurm-cluster.yml` | `slurm_version: "26.05.4"` pinned, with `slurm_src_sha256` | no pin in config (master pinned 23.02.4 in `roles/slurm/defaults`) | Pinned 23.02.4 until 2026-09-30. The reinstall installs 26.05.4 fresh with a new accounting database (no stepped upgrade). A pin keeps a submodule bump from changing Slurm; upstream 26.07 defaults to 26.05.1 (master of upstream: 26.05.3). Flip: remove the pin and the checksum | chunk 5b, 2026-09-30 |
| 8 | `config/group_vars/slurm-cluster.yml` | `slurm_default_group`, `slurm_organization_name`, `slurm_install_spack` removed | defines them | No role or playbook on either branch reads the first two; the third follows from deviation 5. Flip: re-add the lines | chunk 5b |
| 9 | `config/group_vars/all.yml` | rebuilt from the 26.07 `config.example` with the four site values (DNS, timezone, extra packages, `deepops_dir`) | 23.08 example with the same four values | Master's file was otherwise untouched 23.08 example text; the 26.07 example adds the driver branch and open-kernel-module knobs and updates MAAS/NGC defaults. Flip: `git checkout master -- config/group_vars/all.yml` | chunk 5b |
| 10 | `config/group_vars/all.yml` | `users: []` | example `users:` block defining an `nvidia` sudo user with a published password hash | Nothing in the Slurm flow runs the users role and no node has that user, but a sudo account with a public hash should not sit in site config. Flip: restore the block | chunk 5b |
| 11 | `roles/requirements.yml`, `config/group_vars/all.yml` | upstream `nvidia.nvidia_driver v2.3.1`; one `nvidia_driver_branch: "580"` for every GPU node (the `"550"` pins in `config/host_vars/{alanturing,hamilton,roentgen}` were removed 2026-09-29 for the Ubuntu 26.04 reinstall) | `https://github.com/NKI-AI/ansible-role-nvidia-driver` (master), which is upstream v2.3.1 code with only the default branch changed from 515 to 550 | The fork adds nothing but a default. On 22.04 (2026-09-04) the nodes ran 580 (A6000, A100, H100) and 550 (the three Turing nodes), and the per-host pins kept a driver run from changing any node. On Ubuntu 26.04 only 580 and 595 are real server branches (535/550/570 are transitional to 580), 580 drives every remaining GPU, so the pins would have installed 580 anyway. Do not run `nvidia-driver.yml` from this state against the 22.04 nodes: it would move the Turing nodes to 580 and reboot them. The target became Ubuntu 24.04 (2026-09-30); noble-updates has the same 580.178.04. See `docs/kosmos/gpu-inventory.md`. Flip: re-add the host_vars pins | 2026-09-29 |

| 12 | `playbooks/slurm-cluster/slurm.yml`, `config/group_vars/slurm-cluster.yml` | the "Add SSH public key to root user authorized keys" task runs only when `slurm_add_root_ssh_key` is true (site config: false) | upstream: unconditional (since 2020) | The play puts the running admin's `~/.ssh/id_rsa.pub` into root's `authorized_keys` on every compute node, and fails when that file does not exist. Neither is wanted here: no playbook logs in as root (Ansible connects as the admin over Kerberos and uses sudo), and the play's purpose, getting past pam_slurm_adopt, does not apply because the admin groups are in `/etc/localgroups`. Flip: set the variable to true and provide a key | chunk 7 |
| 13 | `config/group_vars/all.yml` | pins `docker_version: '28.3'` and `docker_containerd_version: '1.6.32'` | no pin (the `docker_version` line is commented out), so whatever kubespray defaults to applies | The nine docker nodes run `docker-ce 5:26.1.2` and `containerd.io 1.6.28-2`, installed when the old kubespray defaulted to 26.1; without a pin the version silently follows every submodule bump. 28.3 / 1.6.32 are the 26.07 (kubespray 2.31) defaults. Chosen 2026-09-08 over pinning the running versions (26.1 and 1.6.28 are both still in kubespray's table) so the cluster sits on a supported release rather than the smallest diff. Consequence: the first real run upgrades docker-ce 26.1.2 -> 28.3.3 and containerd.io 1.6.28-2 -> 1.6.32-1 on nine nodes, restarting docker and the exporter containers, so it must run in a scheduled patch window, not on the live cluster. herakles needs `podman-docker` removed first. Note the docker role reads `docker_containerd_version`, not `containerd_version`. Flip: comment both lines out | (this change) |
| 14 | `config/inventory`, `config/host_vars/*`, `config/group_vars/slurm-cluster.yml`, `roles/slurm/templates/etc/slurm/slurm.conf` | partition membership is an inventory group per partition (`partition_a100` etc.); the template loops over `partition_settings` and takes each partition's nodes from `groups`; the `MaxTime` guard tests the partition value it prints; eight host_vars files that only named a partition are deleted and the dead keys removed from the other six; the unused top-level `slurm_max_job_timelimit` is gone | master: `slurm_partition_name` in every host's host_vars, next to `slurm_def_mem_per_cpu` and (five hosts) `slurm_max_job_timelimit`, which nothing reads; the template builds the partition-to-node map with Jinja dict tricks under `# TODO create this as a fact`; the `MaxTime` guard tested the top-level variable, so deleting that line would have made every partition `MaxTime=INFINITE` | The per-host memory and time-limit values were the first draft of the site config (f81872c5, 2024-06-03), superseded the same day by `partition_settings` (a99cfa0d) and never read since; Slurm has no per-node form of either setting, so they could not have been honoured. Membership as inventory groups shows the whole layout in one file and removes the template TODO. Rendered slurm.conf before and after (2026-09-08, `docs/kosmos/render-slurm-conf.yml`): every `PartitionName` line identical apart from partition order (now the order of `partition_settings`) and node order within a6000 (now alphabetical). Flip: `git checkout master -- config/host_vars roles/slurm/templates/etc/slurm/slurm.conf`, delete the `partition_*` groups and re-add the dead keys | 2026-09-08 |
| 15 | `roles/nvtop`, `playbooks/slurm-cluster/nvtop.yml` | `nvtop_version: "3.3.2"` (role default) checked out as a git tag; the build runs only when `nvtop --version` does not already report that version (the version command has `check_mode: false`, so check runs are accurate); the playbook includes the role only on nodes whose `gpus` custom fact is non-zero | master: clones and builds whatever GitHub HEAD is that day on every run, on every slurm-node including gaia; cmake / make install report "changed" each time | Unpinned HEAD gave different checkouts per node (all 3.1.0-based in 2026-09) and a non-idempotent role. 3.3.2 (2026-02-08) is the newest release; nvtop is a monitoring tool outside the job path, so the version bump is low risk, and Ubuntu 22.04's 1.2.2 is why the role exists. Decided 2026-09-08. Flip: set `nvtop_version` to `3.1.0` in group_vars to stay on the current release, or `git checkout master -- roles/nvtop playbooks/slurm-cluster/nvtop.yml` | 2026-09-08 |
| 16 | `config/group_vars/slurm-cluster.yml`, `roles/slurm/templates/etc/slurm/slurm.conf` | `slurm_enable_reconfig_on_restart: true`; template emits `SlurmctldParameters=reconfig_on_restart` | upstream omits the parameter | Shared slurm.conf: a slurmctld restart must make every slurmd reread the file. Slurm added the parameter in 25.11. The 23.02 version guard was dropped after the 26.05.4 reinstall. Flip: set `slurm_enable_reconfig_on_restart: false` | 2026-10-06 |
| 17 | `roles/motd` | `00-header` template without the fifteen unused `tput` colour lines; new `files/50-sysinfo`, a shell replacement for landscape-sysinfo, installed 0755; `50-landscape-sysinfo` set to mode 0000 (through the symlink, onto the package wrapper) instead of deleted; the disable step is `find` + `file` with a keep-list (`motd_keep_executable`, default `91-contract-ua-esm-status`) | master: `find -type f -exec chmod 0000` command on every run (never idempotent, also disabled the ESM status script), header with colour lines, its own copy of the old landscape-sysinfo script (dropped 2026-09-08, see section 2, chunk 4b) | Login latency measured on kosmos 2026-09-16: header 0.07-0.25 s, landscape-sysinfo 0.45-0.55 s on most logins, both on every ssh login before the shell; the shell script gives the same block in 0.05 s. Flip: `git checkout master -- roles/motd` | pending |
| 18 | `playbooks/nvidia-software/nvidia-driver.yml`, `playbooks/nvidia-software/tasks/nvidia-fabricmanager.yml` | on nodes with NVSwitch chips (`gpus.nvswitch_count > 0`: herakles) installs `nvidia-fabricmanager-<branch>` pinned to the installed driver's upstream version, enables the service and waits until `nvidia-smi -q` shows every GPU's fabric `Completed`/`Success` | upstream: fabric manager only in `roles/nvidia-dgx` (DGX OS); master: none, herakles was set up by hand | An HGX system without a fabric manager at the driver's exact version has no working CUDA ("system not yet initialized"); after a clean install nothing else would install it. Ubuntu publishes driver and fabric manager at the same version string. Flip: delete the include | 2026-09-29 |
| 19 | `config/group_vars/all.yml` | `dcgm_pkg_name: datacenter-gpu-manager-4-cuda13` (derived from `nvidia_driver_branch`: 13 for 580 and newer, else 12) | role default `datacenter-gpu-manager` (DCGM 3) | Chosen for Ubuntu 26.04, whose NVIDIA repository carries only DCGM 4; kept for 24.04, where the ubuntu2404 repository has DCGM 4.7 (checked 2026-09-30). On the 22.04 nodes DCGM 3.3.6 is held, so the switch only happens on the reinstall. Flip: delete the line | 2026-09-29 |
| 20 | `roles/facts/files/gpus.fact`, `playbooks/nvidia-software/nvidia-driver.yml`, `config/group_vars/all.yml` | the `gpus` fact adds `pci_ids` (vendor:device of the NVIDIA display controllers) and `nvswitch_count`, both from `lspci -n` (`count` unchanged); the driver playbook refuses a GPU missing from `nvidia_gpu_architectures`, or a legacy architecture (Maxwell, Pascal, Volta) with a branch above 580 or the open kernel modules | `gpus` reports only `count` (by `lspci` name match); no check | Drivers are chosen per architecture and the choice has to be made before a driver exists on a freshly installed node, so it cannot come from `nvidia-smi`; `lspci` names are not reliable (22.04 does not know the H100). Tested 2026-09-29 on six node types: same `count` as the old script. Flip: `git checkout master -- roles/facts/files/gpus.fact` and delete the assert | 2026-09-29 |
| 21 | `roles/slurm/templates/etc/slurm/gres.conf`, `config/group_vars/slurm-cluster.yml` | `slurm_gres_autodetect: nvidia` (unconditional; cluster is on 26.05.4); `gres.conf` is `AutoDetect=nvidia`; the `gpu_topology` host_vars of carlos, plato and schrodinger are deleted | one `Name=gpu File=/dev/nvidiaN Cores=<local_cpulist>` line per GPU from the topology fact, or `AutoDetect=nvml` (which installs CUDA on every Slurm host and builds against NVML) | The generated `Cores=` lists are Linux CPU thread ids (e.g. `0-9,20-29` on a 20-core node); Slurm rejects any list containing an id at or above the core count ("invalid GRES core specification", `bit_unfmt`), so no node had GPU-CPU affinity (survey 2026-09-30, `docs/kosmos/gpu-inventory.md`). The fact also assumes `/dev/nvidiaN` follows PCI order, which is false on six nodes, and aristarchus carried a hand-edited file with two GPUs on the wrong socket. AutoDetect=nvidia (Slurm 24.11+) reads the driver's device minors and converts `local_cpulist` to Slurm core ids, without NVML; it detects no NVLinks. An untyped `Gres=gpu:N` in slurm.conf still matches (the detected type is dropped). The driver must be loaded before slurmd starts. The 24.11 version guard was dropped after the 26.05.4 reinstall. Flip: set `slurm_gres_autodetect: ""` | 2026-10-06 |
| 22 | `roles/apptainer`, `playbooks/container/apptainer.yml`, `playbooks/slurm-cluster.yml`, `config/group_vars/slurm-cluster.yml` | Apptainer 1.5.4 pinned in site config with the release .deb's sha256; the role checksums the download (also in check mode) and installs with `allow_downgrade`; `slurm-cluster.yml` runs it on `slurm-node` behind `slurm_cluster_install_apptainer`; the playbook's default hostlist is `slurm-node` | role default 1.3.3, no checksum, fails on nodes with a newer version; playbook run by hand, default hostlist `all` | Versions had drifted (1.3.3 on eight nodes, 1.4.0 on gaia, 1.5.3 from the PPA on aristarchus), so a container job could behave differently per node, and the role could not bring the two newer nodes back. 1.5.4 (2026-09-22) is the latest release and fixes a high-severity privilege escalation in 1.5.x suid mode. The login node stays without Apptainer for now (team to confirm). Flip: `slurm_cluster_install_apptainer: no` | 2026-09-30 |
| 23 | `roles/slurm/templates/etc/slurm/{slurm,cgroup}.conf`, `roles/slurm/tasks/build.yml`, `roles/slurm/defaults/main.yml`, `config/group_vars/slurm-cluster.yml` | for 26.05: no `AccountingStorageUser`, `CgroupAutomount`, `SwitchType=switch/none`, `JobCompType=jobcomp/none` or JobCredential comments; the tarball is downloaded with `get_url` and checked against `slurm_src_sha256` before unpacking; `hwloc_version: 2.12.2`. PriorityType is site-configured (deviation 49); the role default remains `priority/basic` | upstream: hardcoded multifactor-era defaults, unpack straight from the URL with no checksum, hwloc 2.5.0 | `AccountingStorageUser` is defunct since 25.11 and `CgroupAutomount` is a cgroup v1 option (24.04 runs v2); the other two are the defaults. hwloc 2.5.0-2.7.0 makes slurmd segfault (SchedMD); 2.12.2 is the latest bugfix release of the 2.12 line. Ported from `slurm-upgrade-fixes` without its upgrade playbook. Flip: revert the template lines; `slurm_src_sha256: ""`; drop `hwloc_version` | 2026-09-30 |
| 24 | `playbooks/generic/kernel.yml` (new), `playbooks/slurm-cluster.yml`, `config/group_vars/all.yml` (`kernel_*`, `software_extra_packages`) | installs `linux-generic-hwe-24.04` and its headers; writes `GRUB_CMDLINE_LINUX` (`kernel_cmdline_gpu` on nodes whose `gpus` fact is non-zero, plus `kernel_cmdline_extra`; per host in `config/host_vars`: `pci=realloc=off` on herakles, `iommu=pt` on aristarchus and gaia, as they booted 22.04) and on slurm-node the Slurm role's exact cgroup line; refreshes the distribution facts first (a stale cache would skip the HWE install); one reboot only when grub changed or a newer kernel series is installed (not for a newer build of the running series, e.g. from unattended-upgrades, which would reboot every host in a later run at once), then asserts the new series is running; imported by `slurm-cluster.yml` after chrony, before the driver; `linux-tools-generic-hwe-24.04` instead of `linux-tools-generic` on 24.04 (22.04 keeps `linux-tools-generic`: apt fails on the unknown name even in `--check`) | nothing manages the kernel; the GPU nodes' grub was edited by hand; the Slurm role reboots each node the first time it adds its line | Admins wanted a newer kernel for the hardware: the HWE stack (7.0 from 24.04.5, signed, security updates) instead of mainline builds. DKMS needs headers for the running kernel. `pci=realloc=off` stops the kernel's automatic PCI reallocation (triggered by unassigned SR-IOV BARs) from leaving a GPU without its large BAR; only herakles carried it on 22.04 (snapshot 2026-10-05), so only herakles gets it. Writing the cgroup line here keeps the role's grub task from rebooting nodes in the middle of the Slurm play. Flip: `kernel_manage: false` | 2026-09-30 |
| 25 | `roles/nvidia_dcgm/tasks/main.yml` | `ansible_product_name \| default('')` in the DGX check | `ansible_product_name is search("DGX")` | `ansible_product_name` is a hardware fact; site config gathers only the `min` subset, so on a freshly installed node (empty fact cache) it is undefined and the role fails. Flip: remove the default | 2026-09-30 |
| 26 | `roles/facts/tasks/gather-slurm-nodes.yml`, `roles/slurm/templates/etc/slurm/slurm.conf` | with `-e slurm_nodes_allow_unreachable=true` (reinstall batches only) an unreachable slurm-node does not stop atlas's play (`slurm_nodes_unreachable`); without it the play stops, as before; slurm.conf lists only nodes that were reached and have the custom facts, and partitions only with those nodes | one unreachable node aborts the controller play; a node without facts fails the render | During the reinstall nodes come back one by one; a node joins slurm.conf on the first `slurm-cluster.yml -l atlas,<node>` run. `delegate_facts` on a loop keeps nothing once any item is unreachable (ansible-core 2.17), hence the explicit set_fact. With every node reachable the rendered file is byte-identical. Not the default: after go-live, dropping a briefly unreachable node from slurm.conf (slurmctld restarts) would fail its running jobs and the pending jobs of single-node partitions (h100, cpu, rtx8000). Flip: `git checkout <before> -- roles/facts/tasks/gather-slurm-nodes.yml` and the template loop | 2026-09-30 |
| 27 | `roles/slurm/tasks/controller.yml`, `roles/slurm/defaults/main.yml` | writes `/etc/mysql/mariadb.conf.d/99-slurmdbd.cnf` (InnoDB buffer pool 25 % of RAM up to 4 GiB, log file a quarter of it, `innodb_lock_wait_timeout=900`, `max_allowed_packet=16M`, `innodb_snapshot_isolation=OFF`) and restarts MariaDB before the slurm DB user is created | MariaDB defaults | SchedMD's recommendations for slurmdbd; `innodb_snapshot_isolation` (MariaDB >= 10.6.18) causes rollbacks slurmdbd cannot recover from. Moved from the upgrade playbook into the normal deploy. Flip: `slurm_mariadb_tune: false` | 2026-09-30 |
| 28 | `roles/slurm/tasks/controller.yml`, `config/group_vars/slurm-cluster.yml` (`slurm_qos`) | creates every QOS in `slurm_qos` before slurmctld starts and sets its limits (`sacctmgr modify qos`) after it has started and registered the `gres/gpu` TRES (a new database knows only the built-in TRES, and sacctmgr rejects a `gres/gpu` limit before that; the wait is skipped in check mode; the limits task cannot report changes); asserts that every name in a partition's `slurm_allow_qos` is defined | only the cluster, `compute-account` and the running admin are created; QOS were made by hand | Partitions allow only these QOS and `AccountingStorageEnforce` includes qos, so on a fresh database jobs could not run and `sacctmgr load` of the old associations would fail without them. Flip: `slurm_qos: {}` and drop the tasks | 2026-09-30 |
| 29 | `config/group_vars/slurm-cluster.yml` | `slurm_exporter_build_dir: "{{ deepops_dir }}/build/slurm-exporter"` | upstream role default `/opt/deepops/build/slurm-exporter` | The DeepOps-owned exporter (upstream 7393884e, 59fa7a00, cherry-picked) builds its image locally; every other build directory derives from `deepops_dir`. Flip: delete the line | 2026-09-30 |
| 30 | `config/group_vars/slurm-cluster.yml` | `slurm_password` and `slurm_db_password` read from the YAML file named by `KOSMOS_SLURM_SECRETS_FILE` (set at login on teuwen-ansible by `/etc/profile.d/kosmos-slurm-secrets.sh`); unset variable stops the run | the upstream placeholder strings in plain text | The munge key is derived from `slurm_password`; with the public placeholder anyone could compute it. A shared file for the teuwen-sudoers group instead of an Ansible vault (decided by the admins 2026-09-30); see `docs/kosmos/slurm-secrets.md`. Flip: put the two values back in group_vars | 2026-09-30 |
| 31 | `playbooks/slurm-cluster/slurm-backup.yml` (new) | backs up the accounting database (mysqldump), `sacctmgr` dump, QOS and associations, the whole job history (`sacct` as text, best effort: a failure only warns), the controller's Slurm, MariaDB and rsyslog logs, state directory, configuration and installed Slurm files on the controller, and by default fetches everything except the state directory, logs and installed files to `~/slurm-backups` on the Ansible node | nothing; backups by hand | Needed before the reinstall wipes atlas (runbook step 1.2). Taken from `slurm-upgrade-26.04` (Tim Veenboer, 1b167673, fix 0626c07b) without the stepped-upgrade playbook, which the clean reinstall made obsolete; added the job-history export, the logs and fetches the text exports. For the reinstall the runbook turns the fetch off (teuwen-ansible has about 2 GB free disk and 2 GB memory, and fetch with become reads whole files into memory) and copies the backup from atlas into the admin's network home on rhea instead (2026-10-01). Flip: delete the file | 2026-09-30 |
| 32 | `roles/nodestat`, `playbooks/slurm-cluster/nodestat.yml` (new), `playbooks/slurm-cluster.yml`, `config/group_vars/slurm-cluster.yml` | installs nodestat (github.com/edupooch/nodestat, Eduardo Pooch) as `/usr/local/bin/nodestat` on slurm-node and slurm-login, pinned to a commit with the file's sha256 (0.16 plus our fixes, from the fork `kosmasgal/nodestat`); behind `slurm_cluster_install_nodestat` | nothing: on the 22.04 nodes it was installed by hand (0.14, pip into Python 3.10); the unmerged `nodestat` branch (2024) had a role that pip-installed GitHub HEAD with `include:` | Users rely on it and the reinstall wipes `/usr/local`. A plain file instead of pip: it is one script using only the standard library, and Ubuntu 24.04 refuses pip installs into the system Python. The fields it parses from `scontrol`/`squeue` are printed the same way by Slurm 26.05 (checked in the source). 0.16 has bugs (array jobs show 0 GPUs/0G, `-g` shows every GPU free, drained and DOWN nodes labelled SUSPENDED, jobs under 1G show 0G, a multi-node job's whole allocation shown on each of its nodes); the fixes are on branch `fix-array-jobs-gres-used` of the fork, offered upstream as a pull request. Once it is merged, delete `nodestat_repo` from group_vars and pin the upstream commit and its sha256; keep the fork branch until then, the pin needs the commit. Flip: `slurm_cluster_install_nodestat: no` | 2026-09-30 |
| 33 | `roles/slurm/tasks/munge.yml`, `roles/slurm/tasks/controller.yml` | `diff: false` on the munge key and `slurmdbd.conf` templates | upstream: both show their content in `--diff` | The munge key is derived from `slurm_password` and `slurmdbd.conf` holds `slurm_db_password` (`StoragePass`): a `--check --diff` run piped to `tee` wrote both to a log file. Flip: remove the two lines | 2026-09-30 |
| 34 | `roles/prometheus-slurm-exporter/templates/docker.slurm-exporter.service.j2`, `config/group_vars/slurm-cluster.yml` (`slurmctl_config_dir`) | the exporter container also mounts `slurmctl_config_dir` (`/sw/.slurm`) read-only when it is not `/etc/slurm` | upstream mounts only `/etc/slurm` | On atlas `/etc/slurm/slurm.conf` is a symlink into `/sw/.slurm` (`slurm_conf_symlink`), which dangled inside the container: every scrape failed (`slurm_exporter_collector_errors`) with no Slurm metrics, also on master. Flip: remove the conditional mount | 2026-09-30 |
| 35 | `roles/slurm/tasks/build.yml`, `roles/slurm/templates/etc/slurm/slurmdbd.conf` | the Slurm tarball is not unpacked in check mode; the recursive `deepops_dir` chmod and the Slurm exporter restart run only after a Slurm build; `PidFile=/var/run/slurmdbd/slurmdbd.pid` | upstream: unpack also in check mode (from the URL it worked; from the downloaded file, which check mode does not write, it fails); chmod and exporter restart on every run; `/var/run/slurmdbd.pid` | The dry run against the live cluster stopped in the build on every host. The chmod flipped the exporter's build context to 0755 on every run, which rebuilt and restarted the exporter each time, so no run converged. The 26.05 unit runs slurmdbd as `slurm` with `RuntimeDirectory=slurmdbd`: it cannot write `/var/run/slurmdbd.pid` (error in the log, not fatal). Flip: revert the three changes | 2026-09-30 |
| 36 | `roles/slurm/templates/etc/slurm/epilog.d/41-lastuserjob-ssh`, `prolog.d/50-exclusive-ssh` | match the job user against `localusers` as an exact whole line (`grep -qxF`, `awk '$0 != u'`), rewriting `/etc/localusers` in place | upstream: `grep -w` and `sed "/<user>/d"`, i.e. regex and substring matches | After a user's last job, 41 deleted every line containing the name: a job user `ro` removed `root`, a user `a` every line with an a. Upstream fixed the same pattern in epilog 40 and 42 (cherry-picked) but not here. Flip: `git checkout origin/deepops-26.07 -- <the two files>` | 2026-09-30 |
| 37 | `roles/slurm/vars/ubuntu.yml`, `roles/slurm/defaults/main.yml` (`slurm_configure`, `slurm_configure_nvml`) | Slurm is built with json-c and libyaml (`libjson-c-dev`, `libyaml-dev` build dependencies, `--with-json --with-yaml`). No `libhttp-parser-dev`, no `--with-libhttp-parser`, no libjwt | built without json/yaml: `squeue`, `sinfo`, `sacct`, `scontrol` reject `--json` and `--yaml`. Ubuntu upstream also omits the HTTP parser (RedHat lists `http-parser-devel`) | Machine-readable CLI output. The exporter and nodestat still parse plain text. Explicit `--with-json --with-yaml` make configure fail if a library is missing. REST is not in use, so libjwt and the HTTP parser are omitted for now. slurmctld then logs `cannot create http_parser context` on every start (atlas, 2026-10-06, after 26.05.4): harmless, jobs are unaffected. Install the parser (with libjwt) when we want slurmrestd, then rebuild. See "slurmctld http_parser log". Flip: drop the json/yaml packages and flags | 2026-10-01, parser omit recorded 2026-10-06 |
| 38 | `roles/slurm/tasks/{hwloc,pmix}.yml`, `roles/slurm/defaults/main.yml`, `config/group_vars/slurm-cluster.yml` (`hwloc_src_sha256`, `pmix_version`, `pmix_src_sha256`) | hwloc and PMIx tarballs are downloaded to a file, checked against a pinned sha256 and unpacked (not in check mode), as deviation 23 does for Slurm; `pmix_version` pinned in site config next to its checksum | upstream unpacks both straight from the URL, unchecked | A changed or corrupted download stops the build instead of being compiled into every node. hwloc's sum matches the one on open-mpi.org; PMIx publishes only sha1 for 3.2.3, which the tarball matches. Flip: set the two `*_src_sha256` to `""` (keeps the download-then-unpack) or revert the task files | 2026-10-01 |
| 39 | `roles/slurm/templates/etc/slurm/{prolog,epilog}.d/50-exclusive-gpu` | the GPU power and clock settings are best effort: a failure is logged (`logger -t slurm-prolog`/`slurm-epilog`) and the script goes on | a failure ends the script with an error, which drains the node and requeues the job | The exclusive scripts never ran on 23.02 (the exclusive check in `run-parts.sh` was broken, fixed by the cherry-picked 579dfb1b), so they run for the first time after the reinstall, on every job that gets all CPUs of a node. GeForce cards (RTX 2080 Ti) refuse application clocks; a performance setting must not take a node out of service. The residual-process cleanup in the epilog is unchanged. Flip: remove the `\|\| logger ...` continuations | 2026-10-01 |
| 40 | `roles/nhc/templates/nhc.conf.j2` | on Ubuntu 22.10 and later the sshd check is `check_cmd_status -t 5 -r 0 systemctl is-active --quiet ssh.socket ssh.service`; older releases keep `check_ps_service -u root -d sshd: sshd` | `check_ps_service` on every release | Since 22.10 Ubuntu starts sshd on the first connection (`ssh.socket`). After a reboot nobody has connected to (power cut, crash, a kernel change) there is no sshd process, so the process check drained the node with "sshd not running" until someone logged in and resumed it. During the reinstall Ansible's own connection hides this. `check_cmd_status` is in NHC 1.4.3 (the role's version); `systemctl is-active` succeeds when either unit is active. Switching the nodes back to a permanently running `ssh.service` was not done: changing how sshd starts, over ssh, risks locking every node out. Flip: remove the conditional | 2026-10-01 |
| 41 | `playbooks/nvidia-software/nvidia-driver.yml`, `config/group_vars/all.yml` (`nvidia_driver_unattended_upgrades_blacklist`) | on GPU nodes writes `/etc/apt/apt.conf.d/52kosmos-nvidia-unattended-upgrades`, an `Unattended-Upgrade::Package-Blacklist` of the NVIDIA driver packages (`nvidia-`, `libnvidia-`, the prebuilt `linux-{modules,objects,signatures}-nvidia-` modules; prefix regexes), before the driver install; an empty list removes the file. No `apt-mark hold` | nothing; on 22.04 the driver, DCGM and container toolkit were on `apt-mark hold` by hand (`docs/kosmos/gpu-inventory.md`) | The role installs the 580 branch with `state: present` and no version, and the reinstalled hosts run unattended-upgrades with the `-security` origin, where Ubuntu ships NVIDIA driver fixes. An automatic upgrade replaces the userspace under the loaded module: `nvidia-smi`, NVML and slurmd's `AutoDetect=nvidia` fail with "Driver/library version mismatch" until a reboot, and on herakles the fabric manager stays at the old version (CUDA "system not yet initialized"). The blacklist stops only the automatic path; `apt upgrade` by an admin still works, and a branch change does not first need holds lifted (see "Check-run results" on holds). Driver upgrades are done by hand in a maintenance, with a reboot. Flip: set the list to `[]` | 2026-10-06 |
| 42 | `roles/slurm/tasks/controller.yml` | with `slurm_conf_symlink` the controller renders `slurm.conf` to `/etc/slurm/slurm.conf.shared` on local disk and copies it to `/sw/.slurm/slurm.conf` as the `slurm` user (`runuser`, `cp` + `mv`) when the two checksums differ; `--check --diff` compares against the local copy | the template writes `/sw/.slurm/slurm.conf` as root | kronos squashes root on `/data-pool/software` since 2026-10-05 (found in the first deploy run on 2026-10-06: `Destination /sw/.slurm not writable`; root cannot write from atlas or from an untouched 22.04 node, so the server changed, most likely in its recovery from the OS disk crash). `/sw/.slurm` belongs to `slurm` (uid 22078), which can still write. `runuser` from root needs no sudo rule for `slurm` and no ACLs for Ansible's temporary files; `mv` replaces the file in one step, so `pam_slurm_adopt` never finds it missing (see "Admin lockout"). The local copy is also the last deployed `slurm.conf` on atlas. Flip: revert this change (needs root write access to `/sw` again) | 2026-10-06 |
| 43 | `roles/lmod/tasks/main.yml` | the software and module paths on `/sw` are created in one looped task that does not fail on `Permission denied`; a second task names each path root could not create | two `file` tasks that fail the host | Same root squash as 42: `/sw/modules/all` does not exist and root cannot create it, so every host would drop out of the run at Lmod, before motd, nodestat, monitoring and Apptainer. Lmod then runs with an empty module path; nothing is published under `/sw/modules` today. To create the path, ask the kronos admins, or create it on kronos. Flip: revert this change | 2026-10-06 |
| 44 | `playbooks/slurm-cluster.yml` (`generic/hosts.yml` import) | `when: slurm_configure_etc_hosts \| default(true) \| bool` | `when: "{{ slurm_configure_etc_hosts \| default(true) }}"` | Every run warned `conditional statements should not include jinja2 templating` (2026-10-06 deploy log); newer ansible-core versions are stricter about templates in conditionals. Same result: the site value is `no`. Candidate for upstream. Flip: revert the line | 2026-10-06 |
| 45 | `playbooks/slurm-cluster/monitoring.yml` (new), `roles/grafana/templates/grafana.ini.j2`, `roles/grafana/defaults/main.yml` (`grafana_cfg_anonymous`) | the monitoring server stack is installed by its own playbook on `slurm-master` (atlas), before go-live (runbook 3.4), with `grafana/grafana:13.1.7` and `prom/prometheus:v3.13.4` pinned in `config/group_vars/slurm-cluster.yml` (26.07 pinned 13.1.0 and v3.13.0); Grafana's admin password comes from `grafana_admin_password` in the secrets file and anonymous access is off. `slurm-cluster.yml` and the inventory are unchanged | `slurm-cluster.yml` imports the stack for `{{ slurm_monitoring_group \| default('slurm-metric') }}`, which resolves to the empty `[slurm-metric]` group (below), so nothing is installed; Grafana's role has admin password `deepops` and anonymous viewing on | A play's `hosts:` is templated before hosts are chosen, when group_vars (`slurm_monitoring_group` in `config/group_vars/slurm-cluster.yml`) are not visible; `--list-hosts` shows `hosts (0)` for all twelve monitoring plays (2026-10-07), and atlas has only the node exporter container. A separate playbook keeps the stack out of the reinstall runs; the role default for anonymous access is unchanged. Flip: delete the playbook and the variable; to have `slurm-cluster.yml` install the stack instead, put atlas under `[slurm-metric]` | 2026-10-07 |
| 46 | `roles/slurm/templates/etc/slurm/cgroup.conf` | `ConstrainSwapSpace=yes`, `AllowedSwapSpace=0`: jobs get no swap; a job over its memory is OOM-killed | `ConstrainRAMSpace=yes` only (also upstream): the job cgroup gets `memory.max`, `memory.swap.max` stays `max` | Stress test 2026-10-07: a `--mem=1G` job that allocated 3 GB finished COMPLETED on gaia (MaxRSS about 1 GB, the rest in the 8 GB `/swap.img` the Ubuntu installer creates). gaia and herakles had `/swap.img` active on 22.04 too (aristarchus had it commented out in fstab), so the gap is old. Under cgroup/v2 Slurm sets `memory.swap.max` to the RAM+swap limit minus the RAM limit, 0 here; `MemorySwappiness` is cgroup/v1 only and ignored. Needs `CR_*_Memory` (we have `CR_Core_Memory`). The OS and processes outside jobs can still swap. Takes effect when slurmd restarts (the template notifies it), for jobs started after that. Not done: turning swap off on the nodes (`swapoff`, fstab), which changes the installed hosts and also takes swap from processes outside Slurm. Flip: remove the two lines | 2026-10-07 |
| 47 | `config/group_vars/slurm-cluster.yml` (`partition_settings.h100`) | `slurm_def_mem_per_cpu: 7600` | 10000 | herakles has 192 CPUs and RealMemory 1470391 MB, 7658 MB per CPU. With 10000 an `--exclusive --gres=gpu:8` job without `--mem` asked for 1.92 TB and was refused ("Requested node configuration is not available"), and with `DefCpuPerGPU=24` a single-GPU job got 240 GB by default, so only 6 fit on the 8-GPU node (stress test 2026-10-07; with the CPU doubling of deviation 48 it was 48 CPUs and 480 GB). 192 x 7600 = 1459200 MB leaves 11 GB of margin, which covers RealMemory moving by a few MB between boots (it is 95 % of the memory fact); eight 24-CPU jobs fit. Every other partition stays under its nodes' RealMemory (closest: roentgen, 40 x 6000 = 240000 of 244899). Flip: set 10000 back | 2026-10-07 |
| 48 | `roles/slurm/templates/etc/slurm/slurm.conf` (`SelectTypeParameters`) | `CR_Core_Memory,CR_CORE_DEFAULT_DIST_BLOCK` | the same plus `CR_ONE_TASK_PER_CORE` (upstream since 5fcf1bf4, 2020; also master) | Stress test 2026-10-07: a 1-GPU job got twice the partition's `DefCpuPerGPU` (a6000 32 instead of 16, h100 48 instead of 24), so 1-GPU jobs ran out of CPUs at half the GPUs (herakles: four jobs took all 192 CPUs, four H100s idle); on a busy node the count shrank again, so it also depended on load. On 23.02 a 1-GPU a6000 job got 16 (admins). Slurm 23.11 added a step that turns the CPUs per GPU into that many tasks (`gres_filter.c`, "Limit max_tasks_this_node per the cpus_per_gres request"), and `CR_ONE_TASK_PER_CORE` makes every task a whole core of two threads. SchedMD closed the same report as invalid (ticket 14975, 22.05), so no fix is coming. Without the option `DefCpuPerGPU` and `--cpus-per-gpu` count hardware threads again. Side effect: tasks of a multi-task job (`-n N -c 1`) may share a core's two threads; `--hint=nomultithread` or `--ntasks-per-core=1` restores one per core. Rejected: halving `DefCpuPerGPU` (load-dependent, and `--cpus-per-gpu` still doubles) and `CPUs=` set to the cores (every CPU count, limit and QOS halves). Needs slurmctld and slurmd restarted (every run does). Revisit if multi-task jobs suffer. Flip: add the option back | 2026-10-07 |
| 49 | `roles/slurm/templates/etc/slurm/slurm.conf`, `roles/slurm/defaults/main.yml`, `roles/slurm/tasks/controller.yml`, `config/group_vars/slurm-cluster.yml` | site config sets `priority/multifactor` (role default `priority/basic`); weights are `slurm_priority_weights` (Age=1000, others 0); `SchedulerParameters` from `slurm_scheduler_parameters` (`bf_window=43200`); `AccountingStorageEnforce` unchanged (`associations,limits,qos`; `accrue` is not a value Slurm 26.05 accepts: on 2026-10-07 it made `sacctmgr`, `scontrol` and the daemons refuse `slurm.conf`, and `MaxJobsAccrue` is an association limit enforced through `limits`); `slurm_accounts_managed` creates `aifo`/`radiology`/`mann`/`compute-account` and sets `MaxJobsAccrue=2` (not root/QOS/users) | template hardcoded `PriorityType=priority/basic` and commented example weights (deviation 23); no SchedulerParameters (Slurm backfill defaults, including `bf_window=1440`) | Age-only multifactor so pending jobs climb for one day (integer resolution: ~86 s per point at weight 1000) then cap; ties fall to submit time. Age does not accrue while held or dependent. At most two pending jobs per user accrue Age, so a bulk submit does not age all thirty. Fair share, QOS ranks, TRES/assoc weights, partition PriorityJobFactor, DefaultTime, AccountingStorageTRES and preemption stay as they were. Backfill looks 30 days ahead so a 7- or 30-day job can still fill a hole. Flip: `slurm_priority_type: priority/basic`, delete `slurm_scheduler_parameters` and `slurm_max_jobs_accrue` | 2026-10-07 |
| 50 | `roles/slurm/defaults/main.yml` (`slurm_conf_validate`), `roles/slurm/tasks/{controller,compute,misc-node}.yml` | every `slurm.conf` template task has `validate: env SLURM_CONF=%s <prefix>/bin/scontrol show hostnames localhost`: Slurm's own parser checks the rendered file before it is written; on an error the task fails and the old file stays | written unchecked | 2026-10-07 deploy: an invalid `AccountingStorageEnforce` value (`accrue`, deviation 49) reached `/sw/.slurm/slurm.conf`; every client and daemon refused the file and `pam_slurm_adopt` ended every ssh login to the compute nodes, Ansible's included ("Admin lockout"). Syntax check and ansible-lint do not parse Slurm values. `scontrol` parses the whole file at start-up and exits 1 on a rejected value; `show hostnames` needs no slurmctld (checked: rc 0 with an unreachable `SlurmctldHost`, rc 1 for `accrue` and for a bad `SelectTypeParameters` token). Does not check `gres.conf`, `cgroup.conf` or values Slurm only rejects at daemon start. Flip: set `slurm_conf_validate` to a command that always succeeds, or remove the `validate:` lines | 2026-10-07 |
| 51 | `roles/slurm/tasks/compute.yml` (both `/etc/pam.d/sshd` blocks) | the `pam_listfile` lines for `/etc/localusers` and `/etc/localgroups` come before `pam_slurm_adopt` | `pam_slurm_adopt` (`action_no_jobs=ignore`) first, admins after it | Part 1 of the fix in "Admin lockout through pam_slurm_adopt": `pam_slurm_adopt` calls `fatal()` inside sshd when it cannot read `slurm.conf`, so the admin lines were never reached and admins were locked out with everyone else (2026-10-05 `/sw` gone, 2026-10-07 invalid value). A `sufficient` success ends the account stack, so admins never run Slurm code at login. Users are unchanged (adopted with a job, refused without). Cost: an admin's ssh session is not adopted into the cgroup of their own job on that node. The `blockinfile` markers are unchanged, so a run replaces the block in place. Flip: put the `pam_slurm_adopt ... action_no_jobs=ignore` line first again | 2026-10-07 |
| 52 | `config/inventory-file-servers` (new), `config/inventory` (storage comment), `playbooks/slurm-cluster/file-server-node-exporter.yml` (new), `roles/prometheus-node-exporter/{defaults/main.yml,templates/node-exporter.yml.j2}`, `config/group_vars/slurm-cluster.yml` (`node_exporter_extra_targets`) | the file servers rhea and kronos get Ubuntu's `prometheus-node-exporter` package (without recommends) from their own playbook and inventory file; Prometheus on atlas scrapes them through `node_exporter_extra_targets: [rhea, kronos]`, appended to the `slurm-node` targets in the endpoints file (same job and `module: node-exporter` label, so the `InstanceDown` alert covers them) | rhea and kronos commented out in the inventory; nothing monitors them | Wanted in Grafana (2026-10-29): node exporter only, no Slurm, no GPU. Kept out of `config/inventory` because every host there is in `all` and most `slurm-cluster.yml` plays default to `all` (chrony, `kernel.yml` with its reboot, driver, CUDA, docker, motd): one run without `--limit` would reach the NFS servers every node mounts `/home` and `/sw` from. The package instead of the docker container, so the file servers get no docker-ce and no docker iptables rules. Its version is the distribution's, not the nodes' v1.11.1; the `node_*` metric names are the same. Flip: `node_exporter_extra_targets: []`, rerun the node exporter playbook on atlas, `apt remove prometheus-node-exporter` on both | 2026-10-29 |
| 53 | `roles/create-mounts/tasks/main.yml`, `roles/create-mounts/defaults/main.yml` (`create_mounts_retired`, `create_mounts_compat_links`) | kronos `groups/public` is no longer mounted; rhea `project-pool/projects` is mounted at `/mnt/rhea/projects`, next to `/mnt/rhea/data_{public,private}`. After `mount -a`, a real run (not check mode) lazily unmounts every path in `create_mounts_retired` (`/data/groups/public`, `/projects`) that is still mounted, removes its local directory with `rmdir` (a non-empty one fails the host and nothing is deleted), and creates the symlinks in `create_mounts_compat_links` (`/projects` -> `/mnt/rhea/projects`, temporary) | mounts `/data/groups/public` and rhea projects at `/projects` | Decided by the admins for the patch day of 2026-11-09. `mount -a` never unmounts, so without the cleanup tasks the old mounts would stay until the next reboot. Lazy unmount because `/projects` carries one NFSv4 submount per project dataset (rhea exports with crossmnt, see "Fact gathering fails on nodes with many NFS submounts") and a plain `umount` fails while any is held open; processes that hold a file there keep it until they close it. The symlink keeps user scripts, job scripts, symlinks and virtualenvs/conda envs that hold the old `/projects` path working while users move to the new path; the cleanup skips a path that is already a symlink, because `umount` would follow it to the new mount. The link is removed on the 2026-12-07 patch day (announced to users), see section 2. Flip: restore both fstab lines and directories, empty both lists, `rm /projects`, rerun `create_mounts.yml` | 2026-11-09 |
| 54 | `playbooks/slurm-cluster/mount_scratch_disks.yml` (export play), `config/host_vars/gaia` (`scratch_export_address`) | every scratch node exports `/processing` to each `mount-scratch` host by IP address (`scratch_export_address` in that host's host_vars; gaia: `192.168.200.30`). The play fails unless every client has an IPv4 `scratch_export_address` that matches `getent ahostsv4 <client>` on the node (the lookup also runs under `--check`). The `lineinfile` regexp replaces the old hostname line (`gaia` or `gaia.rhpc.nki.nl`) in place; `exportfs -ra` runs as a handler, only when `/etc/exports` changed | exports `/processing gaia(...)` by hostname and runs `exportfs -a` on every run (always "changed") | Incident 2026-12-09 ("Scratch exports lost after unattended upgrades", section 2): `exportfs` resolves hostnames when nfs-server starts; with DNS down at that moment it skips the entry, the node then refuses every request from gaia (error 13 on gaia) and nothing re-reads the exports until `exportfs -ra` or a reboot. An IP needs no DNS at nfs-server start. DNS is only used at deploy time, to catch a wrong or stale address. If gaia ever changes address, update host_vars first: the play fails before it touches `/etc/exports`. Flip: line back to `/processing {{ item }}(rw,sync,no_subtree_check)`, drop the asserts and `scratch_export_address` | 2026-12-09 (`--check --diff` clean on all scratch nodes; real run: pending) |
| 55 | `roles/nvidia-gds/` (new), `playbooks/nvidia-software/nvidia-gds.yml` (new), `playbooks/slurm-cluster.yml` (imported after the CUDA play, `slurm_cluster_install_gds`), `config/host_vars/herakles` (`gds_enabled`, `kernel_cmdline_gpu`) | herakles gets GPUDirect Storage for `/processing`: `nvidia-fs-dkms` from NVIDIA's CUDA apt repository (added with an apt pin that lets only `nvidia-fs*` come from it, so the driver stays Ubuntu's 580-server), `nvidia-fs` loaded at boot, a minimal `/etc/cufile.json` (compat mode allowed), and `iommu=pt pci=disable_acs_redir=pci:1000:c030` added to its `kernel_cmdline_gpu` (`kernel.yml` writes grub and reboots). No CUDA toolkit and no `libcufile` on the node: users get `libcufile` from conda/pip. Other hosts: the role ends at its first task | nothing | Wanted by the admins (2026-12-07) for GPU jobs that read from local scratch. Survey of the scratch nodes (2026-12-07): only herakles has `/processing` on NVMe the kernel's nvme driver owns (ext4 on md RAID0 over six NVMe drives); the A100/A6000 nodes have their NVMe RAID0 behind a controller that presents one `/dev/sdX` volume (no NVMe devices visible), the 2080 Ti nodes and roentgen have SCSI/SATA disks, so GDS would only run in compatibility mode there. On herakles six of the eight GPUs share a Broadcom PEX890xx switch with one NVMe drive; ACS redirect was on for every switch port (the kernel enables it when the IOMMU is on), which sends GPU-NVMe DMA up to the root complex. `iommu=pt` because GDS needs the IOMMU off or in passthrough; there are no VMs. Changing `kernel_cmdline_gpu` makes the next `kernel.yml` run reboot herakles: drain it first. Not validated yet (`gdscheck -p`, `gdsio`), see section 2. Flip: `gds_enabled: false`, drop the two arguments from `kernel_cmdline_gpu`, rerun `kernel.yml`; `apt purge nvidia-fs-dkms`, remove `/etc/modules-load.d/nvidia-fs.conf`, `/etc/cufile.json` and `/etc/apt/preferences.d/cuda-repo-gds-only` (and the `cuda-keyring` package) | 2026-12-07 |

### Master changes not carried over (superseded upstream)

These master changes were not carried over because 26.07 already contains the
same fix or removed the code in question.

- `include:` in playbooks and roles. Removed in ansible-core 2.16; 26.07 uses
  `import_playbook` / `include_tasks` everywhere. Master's top-level
  `playbooks/slurm-cluster.yml` still uses `include:` and no longer runs on
  current Ansible.
- RHEL 7 `yum` tasks in the slurm role, old molecule images, older
  `50-exclusive-gpu` epilog: master is simply older than 26.07 here.
- `playbooks/container/docker.yml`: master fixed the kubespray-defaults path
  (`kubespray-defaults/defaults/main/main.yml`); 26.07 ships its own fix for
  the newer kubespray (`kubespray_defaults/...`, underscore). Master's path
  does not exist in the kubespray version the branch carries.
- `playbooks/slurm-cluster.yml`: master commented out the nfs-server line.
  Upstream guards it with `slurm_enable_nfs_server`, which site config sets
  to `false`, so the line is left as upstream has it. Same effect.
- `playbooks/slurm-cluster.yml`: master adds `spack-modules.yml` guarded by
  `slurm_install_spack`. Not added, follows from deviation 5.
- `.gitmodules` / `submodules/`: master removed `packer-maas` and bumped
  kubespray; 26.07 carries its own submodule set (kubespray 2.31).
- `config/nvidia-mig-config.yml`: master deleted the `all-7g.80gb` profile
  from the example. Taken from the 26.07 example as is; `mig_manager_profile`
  is `all-disabled` so no profile is applied.
- Deleted upstream directories (k8s, DGX, PXE, virtual, ~8000 lines) are not
  deleted on this branch. Keeping the tree identical to the tag makes future
  upgrades a clean rebase.

### Behavior differences vs the running cluster

Changes the upgrade brings that we accept rather than pin back. Also listed
in the table above where a flip is possible.

- `nvidia-dcgm-exporter` container image: `2.1.8-2.4.0-rc.2-ubuntu20.04` ->
  `4.5.3-4.8.2-distroless` (role default; monitoring is enabled).
- `standalone-container-registry` image `registry:2.8` -> `3.1.1` and
  nginx cache proxy `0.6.4` -> `0.6.5`: both features are off in site config.
- Galaxy roles/collections move to the 26.07 pins (`ansible.posix`,
  `community.general`, `community.docker`, `devsec.hardening` replaces the
  old `dev-sec` roles). Run `ansible-galaxy install -r roles/requirements.yml`
  in your clone before the first run (README setup block).

## 2. Things to address after the port

Found while porting, deliberately left as on master. Not fixed because the
port should not change how things are done without consulting the other
admins.

Every item below was re-checked on 2026-09-08 against the branch and all
ten compute nodes (two independent passes). Items that turned out not to be
issues were removed; corrections are marked "corrected 2026-09-08".

**By priority:**

- **High, after the reinstall: make the repository private** (decided
  2026-10-01). `NKI-AI/kosmos-cluster` is public. No secret values are in
  it (deviation 30), but it maps the cluster: hostnames, partitions, admin
  group names, NFS servers, and
  that the 23.02 cluster's munge key is derived from the public DeepOps
  placeholder (true until the reinstall). It is a GitHub fork of
  `NVIDIA/deepops`, and GitHub does not switch a public fork to private:
  ask GitHub support to detach it from the fork network, or mirror it into
  a new private repository and repoint every clone's `origin` (teuwen-ansible
  and the admins' clones). Going private does not take back what was
  already public: scan the git history for real secrets first and rotate
  anything found.
- **Blocking a real run of `slurm.yml`: the munge key.** env-26.07 hashes
  `slurm_password` differently from the old env, so any real run rewrites
  the munge key on the hosts it touches and cuts them off from the rest
  (see "Check-run results", 2026-09-08). Resolved by the reinstall: every
  host gets the key derived from the secrets file (deviation 30) on its
  first run from env-26.07. Check runs are unaffected. (Earlier blocker,
  admin login to kosmos, was restored by IT on 2026-09-08; step 6 of
  "Before the first run" is done.)
- **Part 1 done 2026-10-07 (deviation 51), part 2 after go-live: admins
  locked out of every compute node when `slurm.conf` cannot be read**
  (incidents 2026-10-05 and 2026-10-07). Admins now come first in the PAM
  stack; the controller also refuses to write a `slurm.conf` Slurm cannot
  parse (deviation 50). Left: take kronos out of the path (part 2 below).
  See "Admin lockout through pam_slurm_adopt" below.
- **After go-live, not blocking: configless Slurm.** See "Configless Slurm"
  below.
- **After go-live, not blocking: fair share (and later QOS ranks).**
  Age-only multifactor is in (deviation 49): `PriorityWeightFairshare=0`.
  Fair share still needs a share model (group accounts `aifo`,
  `radiology`, `mann` in `slurm_accounts`; the playbook admin user stays
  on `compute-account`),
  `PriorityDecayHalfLife`, and an announcement. Set
  `slurm_priority_weights.Fairshare` in site config, deploy with `slurm.yml`,
  check `sprio` and `sshare`. QOS TRES limits stay as they are; QOS
  `Priority` / `PriorityWeightQOS` is a separate pass.
- **After go-live, not blocking: Docker and containerd onto supported
  versions** (decided 2026-10-01). The reinstall keeps the pin of deviation
  13: Docker 28.3 (28.3.3) and containerd.io 1.6.32, kubespray 2.31's
  defaults and the newest Docker in its table
  (`submodules/kubespray/roles/container-engine/docker/vars/ubuntu.yml`).
  Both are out of support: containerd 1.6 ended 2025-08-23, the Docker 28
  line ended at 28.5.2; current is Docker 29.8.2, which needs containerd.io
  >= 2.1.5 (Docker's noble repository, 2026-10-01). Docker only runs the
  monitoring containers here (jobs use Apptainer/enroot, users have no
  access to the daemon), so a failed upgrade costs monitoring on one node.
  To do: test on one node (gaia) with `docker_version: latest` and
  `docker_containerd_version: latest` (the role's table maps both to the
  unversioned package, and the role holds the packages after install), or
  wait for a kubespray bump that lists Docker 29; then pin the result in
  `config/group_vars/all.yml`. Watch for Docker 29's changed defaults (the
  containerd image store on fresh installs, a higher minimum API version).
- **After go-live, not blocking: kernel options outside `kernel.yml`**
  (found 2026-10-06). After the reinstall herakles boots with
  `pci=realloc=off` twice: once from `GRUB_CMDLINE_LINUX`, which
  `kernel.yml` writes, and once from `GRUB_CMDLINE_LINUX_DEFAULT="pci=realloc=off"`
  in `/etc/default/grub`, which nothing in the repo writes. Most likely
  the Ubuntu installer copied it from its own boot line (options after
  `---` are kept in the installed system), so IT may have needed it to boot
  the installer on herakles; ask IT. The duplicate is harmless, but the
  option stays on the node even if `kernel_cmdline_gpu` is removed from
  `config/host_vars/herakles`. atlas, kosmos and aristarchus boot without
  extra options; gaia and the second wave are not checked yet. When all
  twelve are in, check every host (read-only, no sudo):
  `ansible -k -m command -a 'grep -n CMDLINE_LINUX_DEFAULT /etc/default/grub' all`.
  Then either let `kernel.yml` set `GRUB_CMDLINE_LINUX_DEFAULT=""` (removes
  such leftovers everywhere and keeps them out, but also anything IT puts
  there on purpose, e.g. a serial console; the reboot it triggers needs a
  drain), or, if only herakles has one, leave it and note it in
  `config/host_vars/herakles`. No hand edits on the nodes in the meantime
  (admins' decision).
- **After go-live, not blocking: kronos squashes root on `/sw`** (found
  2026-10-06; root cannot write from atlas or from an untouched 22.04 node,
  so the export changed, most likely when kronos came back from its OS disk
  crash on 2026-10-05). Deviations 42 and 43 work around it. Ask the kronos
  admins whether it is intended. If root write access comes back, the two
  deviations can stay (they work either way) or be reverted. Either way
  `/sw/modules/all` (Lmod's module path) does not exist; create it on kronos
  if modules are ever published there, or decide to drop Lmod
  (`slurm_install_lmod`). Configless Slurm (below) removes the `slurm.conf`
  part of the dependency.
- **Next patch: node exporter on the file servers** (prepared 2026-10-29,
  deviation 52, not run yet). From teuwen-ansible, after checking that ssh
  and sudo work on rhea and kronos:

  ```bash
  ansible-playbook -K --check --diff -i config/inventory-file-servers \
      playbooks/slurm-cluster/file-server-node-exporter.yml | cat
  ansible-playbook -K -i config/inventory-file-servers \
      playbooks/slurm-cluster/file-server-node-exporter.yml | cat
  ansible-playbook -K --check --diff -l atlas playbooks/slurm-cluster/prometheus-node-exporter.yml | cat
  ansible-playbook -K -l atlas playbooks/slurm-cluster/prometheus-node-exporter.yml | cat
  ```

  The check run of the first playbook shows the package as changed and
  skips the service task (no unit before the install). Expected on atlas:
  only `/etc/prometheus/endpoints/node-exporter.yml` changes (two targets
  added). Check from atlas that
  `curl -s http://rhea:9100/metrics | grep -m1 node_uname_info` answers
  (also for kronos; no answer means a firewall on the file server), then
  `http://atlas:9090/targets` lists `rhea:9100` and `kronos:9100` UP. Later
  runs of the node exporter playbook on the other nodes rewrite their
  copy of the same file too (shown as changed, harmless: only atlas's
  Prometheus reads it). Grafana: the only provisioned dashboard ("GPU
  Nodes") takes its host list from DCGM metrics, so hosts without GPUs
  (the file servers, gaia) are not in it; a node dashboard is still to be
  decided.
- **After go-live, team decision: `EnforcePartLimits=ALL`** (found in the
  stress test 2026-10-07). `slurm.conf` does not set it (nor does master),
  so the default `NO` applies: a job whose QOS is not in the partition's
  `AllowQos`, or whose time limit is above `MaxTime`, is accepted by
  `sbatch` and stays PENDING until someone cancels it ("Job's QOS not
  permitted to use this partition", `PartitionTimeLimit`). The same holds
  for the partition's `MaxNodes`, `MaxMemPerCPU`, `AllowAccounts`,
  `AllowGroups` and for more nodes than the partition has. `ALL` rejects
  such a job at submission with an error from `sbatch`; `ANY` differs
  only for jobs submitted to several partitions (accepted if one partition
  fits; `ALL` needs all of them to fit). For: users get the error at once
  instead of finding a stuck job in `squeue` hours later, and no dead jobs
  or arrays sit in the queue. Against: a job is also rejected when the
  partition is short of nodes for it, e.g. while hosts are left out of
  `slurm.conf` during a reinstall or after a node is removed, where today
  it would wait; scripts that submit first and fix the QOS or time limit
  with `scontrol update` afterwards break; multi-partition submissions need
  `ANY` or must fit everywhere. Jobs already queued are not affected. To
  do: decide, add the line to `roles/slurm/templates/etc/slurm/slurm.conf`,
  run the controller play (slurmctld reads it on `scontrol reconfigure`),
  announce it, and change runbook step 2.6 back to "is rejected".
- **Patch day 2026-12-07: remove the `/projects` symlink** (announced to
  users on 2026-11-09, deviation 53). Empty `create_mounts_compat_links` in
  `roles/create-mounts/defaults/main.yml` (and drop `/projects` from
  `create_mounts_retired` once the link is gone), commit, then remove the
  link on every host:
  `ansible slurm-cluster -K -b -f 4 -m file -a "path=/projects state=absent" | cat`
  (on a link, `state=absent` removes only the link). By hand: `sudo rm
  /projects`, no trailing slash, no `-r`. Check: `ls -ld /projects` reports
  "No such file or directory" on every host.
- **When 26.11 is released and has a point release: upgrade Slurm to 26.11,
  then GPU selection by NVLink (`AutoDetect=nvml`)** (recorded
  2026-11-09). Trigger: users found FSDP slow on the A100 nodes because
  their GPUs sat on both sockets. Cause: Slurm hands out GPUs on the
  sockets where it placed the job's CPUs (`_set_node_bits` in
  `src/plugins/select/cons_tres/gres_select_filter.c`), so a job whose CPUs
  span both sockets gets GPUs from both. Decided for now (2026-11-09):
  users add `--gres-flags=enforce-binding` to multi-GPU jobs; the sbatch man
  page says a 2-GPU job then waits for two GPUs on one socket. Not a
  cluster default (`SelectTypeParameters=...,ENFORCE_BINDING_GRES`):
  alanturing and hamilton have all 8 GPUs on socket 0 (10 cores) and
  `DefCpuPerGPU=4`, so only 5 of their 8 GPUs could run at once.
  `AutoDetect=nvml` would also tell Slurm which GPUs share an NVLink bridge
  (the A100 and A6000 nodes are bridged in pairs), but every 26.05 release
  (26.05.5 included) sorts that link matrix backwards: after the first GPU
  it picks the least-linked one on the socket, so a 2-GPU job would miss its
  NVLink partner. `AutoDetect=nvidia` provides no links, so GPUs go in PCI
  order. SchedMD fixed it on master only (a91ef327bd "Fix link-count sort
  order in GRES selection", 7714f4e162 "Fix restart index in link-based
  GRES selection", 2026-08-11); 26.11.0rc1 (2026-11-06) has both. To do,
  in a planned maintenance, not a patch day: back up the database
  (`slurm-backup.yml`), read the 26.11 release notes for removed or renamed
  `slurm.conf` options, update `slurm_version` and `slurm_src_sha256`,
  let slurmdbd convert the database before slurmctld starts, rebuild on
  every host, rerun the runbook tests. For NVML, the build needs `nvml.h`:
  the role's `slurm_autodetect_nvml: true` installs the latest full CUDA
  toolkit on every Slurm host (`nvidia_cuda` role) and a profile script
  that puts it on everyone's PATH; installing only `cuda-nvml-dev-13-0`
  (matches driver 580) on the GPU nodes and configuring with
  `--with-nvml=/usr/local/cuda-13.0/targets/x86_64-linux` is enough
  (configure looks for `include/nvml.h` and `lib/stubs/libnvidia-ml.so`).
  An unchanged version does not rebuild, so add `slurm_force_rebuild` or a
  check for `/usr/local/lib/slurm/gpu_nvml.so`. Check that file before
  restarting slurmd: a build without NVML does not fail, slurmd only logs
  "We were configured to autodetect nvml functionality, but we weren't able
  to find that lib when Slurm was configured" and falls back to
  `gpu/generic` (no detection, no device files, no CPU affinity;
  `src/interfaces/gpu.c`). The same fallback makes `AutoDetect=nvml`
  harmless on gaia, which has no driver.
- **aristarchus and ptolemaeus run with 5 and 7 GPUs until their dead
  A6000s are replaced** (since 2026-11-13). One RTX A6000 on each node
  fails with "RmInitAdapter failed"; IT ruled out slot, kernel, firmware
  and driver, the fault follows the card. Since the boot of 2026-11-13
  ~13:27 the two cards are absent from `lspci` (they were at
  `0000:81:00.0` on aristarchus and `0000:25:00.0` on ptolemaeus). How IT
  hid them is not confirmed (probably the slots disabled in the BIOS), so
  it is not known whether that survives a reboot. `Gres=gpu:N` in
  `slurm.conf` is the `lspci` count (topology fact), so
  `slurm.yml -l atlas,aristarchus,ptolemaeus` set 5 and 7; nothing in the
  repo changed. The count has to match what the driver sees: with
  `AutoDetect=nvidia` slurmd lists every card bound to the driver
  (`/proc/driver/nvidia/gpus`), also one that cannot initialise. A
  configured count above that makes the node invalid ("gres/gpu count
  reported lower than configured"); a count below it keeps the first N
  cards by position, which can include the dead one. To do: after every
  reboot of these two nodes (next: patch day 2026-12-07), before resuming
  them, check that `ls /proc/driver/nvidia/gpus | wc -l` and
  `nvidia-smi -L | wc -l` both give 5 and 7. When the replacement cards
  are in (slots enabled again if they were disabled), rerun the same
  playbook for 6 and 8 and tell users that `--exclude=ptolemaeus` can go.
  Do not hide a card with
  `echo 1 > /sys/bus/pci/devices/<addr>/remove` on a node in service: on a
  healthy card the write blocks, uninterruptibly, until every process that
  holds the GPU (DCGM, the DCGM exporter) has closed it.
- **Low priority: MySQL connector deprecation.** The slurm role installs
  `python3-mysqldb` for the `community.mysql` modules on atlas, which warn
  that MySQLdb support will be removed (and that `column_case_sensitive`
  will change its default). Switch to `python3-pymysql`
  (`roles/slurm/tasks/controller.yml`, "install dependencies") and set
  `column_case_sensitive` explicitly on the `mysql_user` task, then check
  that the slurmdbd user and grants are unchanged.

### GPUDirect Storage on herakles: validate (deviation 54, recorded 2026-12-07)

Before the first real run, check with `--check --diff -l herakles` that the CUDA
repository resolves for 24.04 and that `nvidia-fs-dkms` builds against the HWE 7.0
kernel and the proprietary 580-server driver (`dkms status` on a failure). After
`kernel.yml` has rebooted herakles:

- `sudo lspci -vvv | grep -E '^[0-9a-f]{2,4}:|ACSCtl' | grep -B1 ACSCtl`: the
  `1000:c030` ports show `ReqRedir- CmpltRedir-`; the AMD root ports stay `+`.
- In a job, from a conda env with `libcufile` and the GDS tools: `gdscheck -p`
  reports NVMe and the IOMMU (passthrough) as supported; then `gdsio` on
  `/processing` with `-x 0` (GPU direct) against `-x 2` (CPU to GPU), with
  `CUFILE_ALLOW_COMPAT_MODE=false`, for one GPU on each socket
  (`CUDA_DEVICE_ORDER=PCI_BUS_ID`). `/proc/driver/nvidia-fs/stats` must count
  up during the GPU direct run.

`/processing` is RAID0 with a 512K chunk over six drives (four on socket 0, two
on socket 1), so a GPU reads at most a sixth from the drive under its own
switch; socket 1 GPUs read four sixths across the socket link. If GPU direct
is not clearly faster than CPU to GPU, per-GPU filesystems are the next step
(not planned). The other scratch nodes would need their NVMe drives visible
as NVMe devices (not behind the RAID controller) and `/processing` rebuilt
with mdadm before GDS can help there.

### slurmctld http_parser log (not an issue for now, recorded 2026-10-06)

On atlas after the 26.05.4 reinstall, every slurmctld start logs
`cannot create http_parser context` (and the matching plugin-load failure).
That is **not a problem today**. Jobs, `sinfo`, accounting and the
first-batch Gres check were fine. Ignore the line; do not rebuild only to
make it go away.

The missing piece is Slurm's HTTP parser plugin (`http_parser/libhttp_parser`
or `llhttp`), used by **slurmrestd** and slurmctld's optional HTTP listener.
SchedMD lists it under related software for the REST API. We do not run
that, so it is omitted together with libjwt (deviation 37). Upstream Ubuntu
`slurm_build_deps` never had `libhttp-parser-dev`; RedHat has
`http-parser-devel`.

When we want REST, add `libhttp-parser-dev` (and libjwt), pass
`--with-libhttp-parser`, and rebuild with `slurm_force_rebuild=true`. Until
then, leave the build as it is.

### slurmctld cgroup.conf log (not an issue for now, recorded 2026-10-06)

On atlas after the 26.05.4 reinstall, every slurmctld start logs
`No cgroup.conf file (/etc/slurm/cgroup.conf), using defaults` and
`No memory enforcing mechanism configured`. That is **not a problem
today**. Job cgroups are applied by slurmd/slurmstepd from each compute
node's own file (`ConstrainCores/Devices/RAMSpace=yes`). Scheduling of
memory is `SelectTypeParameters=CR_Core_Memory` in `slurm.conf`. First-batch
nodes that ran the compute play already have `/etc/slurm/cgroup.conf`.

The role only templates that file in `compute.yml` (upstream does the
same). atlas is the controller, so the task never ran. slurmctld still
opens `cgroup.conf` at start and reports its **local** view.

Leave it. Copying the file onto atlas is not required for jobs or for
scheduling. It would only silence those two lines. Until then, ignore
them.

### Configless Slurm (follow-up after go-live, decided 2026-10-01)

Today (master and this branch, `slurm_conf_symlink: true`): the controller
play renders `slurm.conf` into the shared `/sw/.slurm` (`slurmctl_config_dir`),
and every other host's `/etc/slurm/slurm.conf` is a symlink to it
(`roles/slurm/tasks/{controller,compute,misc-node}.yml`). The other config
files (`gres.conf`, `cgroup.conf`, ...) are rendered on each host. Upstream's
default (`false`) renders a copy of `slurm.conf` on every host instead.

Costs of the symlink: `slurmd` cannot start, and the Slurm commands on kosmos
fail, while `/sw` is not mounted; ssh to the compute nodes fails for
everyone, admins included (see "Admin lockout through pam_slurm_adopt");
the link needed a workaround for the exporter container (deviation 34).

Configless (SchedMD's recommended setup since Slurm 20.02):
`SlurmctldParameters=enable_configless` on atlas, `slurmd --conf-server atlas`
(or a DNS SRV record) on the nodes and kosmos. slurmd fetches `slurm.conf`,
`gres.conf`, `cgroup.conf` and the rest from slurmctld at start and on
`scontrol reconfigure`; no shared file and no links. The role has no support
for it (nothing in `roles/slurm` mentions it).

What it does not change: only the controller play builds `slurm.conf` from
every node's facts, so a run that adds nodes still has to include atlas.

Not done before the reinstall: it changes how slurmd starts on every host,
the login node, the exporter mounts and the shared-config paths, with no
time to test it. To do: the role change behind a variable, a test on one
node, then the switch; drop `slurm_conf_symlink`, `slurmctl_config_dir` and
deviation 34 afterwards. Check first which files configless serves in 26.05
(prolog/epilog scripts are deployed by Ansible either way).

### Admin lockout through pam_slurm_adopt (incident 2026-10-05)

What happened: kronos crashed (its OS SSDs) on the morning of the
maintenance and came back up. atlas and kosmos were rebooted and mounted
`/sw` (`kronos:/data-pool/software`) again; the compute nodes kept their
old mount, which no longer worked. From then on ssh to every compute node
failed for everyone, admins included, and slurmd was down on the nodes
(`Not responding`, port 6818 refused). kosmos was not affected.

The client sees authentication succeed (Kerberos or password) and then
`Connection closed by UNKNOWN port 65535`. The node's syslog (copy on
atlas in `/var/log/deepops-hosts/<node>/`):

```
pam_slurm_adopt: error: resolve_ctls_from_dns_srv: res_nsearch error: Unknown host
pam_slurm_adopt: error: fetch_config: DNS SRV lookup failed
pam_slurm_adopt: fatal: Could not establish a configuration source
```

Why: the PAM account stack that `roles/slurm/tasks/compute.yml` writes into
`/etc/pam.d/sshd` calls `pam_slurm_adopt` first and lets admins in
(`/etc/localusers`, `/etc/localgroups`) only after it. `pam_slurm_adopt`
runs inside the sshd process and reads `/etc/slurm/slurm.conf`, a symlink
to `/sw/.slurm/slurm.conf`. Without it, libslurm tries configless (a DNS SRV
record, which does not exist), then calls `fatal()`, which exits the sshd
process instead of returning a PAM error. The admin lines are never
reached, and the leading `-` only covers a missing module file. Ansible
cannot reach the nodes either (same ssh), so the only way in is the
console.

Recovery on a node: get `slurm.conf` readable again, e.g. from the BMC
console (`umount -l /sw && mount /sw`) or a reboot once kronos exports
`/sw` again. ssh works as soon as the file is readable.

Second time, 2026-10-07: the deploy wrote a `slurm.conf` with an invalid
value (`AccountingStorageEnforce=...,accrue`, deviation 49). Same symptom
(`Connection closed by UNKNOWN port 65535` for everyone, Ansible included),
same mechanism (`fatal()` on a config error). Fixed by correcting the file on
atlas (`runuser -u slurm -- sed -i ...` on `/sw/.slurm/slurm.conf`); ssh
worked again at once. Since then the controller checks a rendered
`slurm.conf` with `scontrol` before writing it (deviation 50).

Fix, two parts:

1. **Done 2026-10-07 (deviation 51). Admins first in the PAM stack.** Move the two `pam_listfile` lines
   above the first `pam_slurm_adopt` line in both blocks of
   `roles/slurm/tasks/compute.yml` (the `blockinfile` markers stay, so a
   run replaces the block in place). A `sufficient` success ends the stack,
   so admins never load Slurm code at login and any Slurm failure (missing
   config, broken library, slurmd down) leaves them a way in. Cost: an
   admin's ssh session is no longer adopted into the cgroup of their own
   job on that node; users are unchanged. Test on one node with a second
   session open (a wrong account line locks everyone out): admin without a
   job gets in, user without a job is refused, user with a job is adopted.
   Deviation from upstream's order; record it in section 1.
2. **Take kronos out of the path for `slurm.conf`.** Configless Slurm (next
   section): slurmd keeps a copy of the config on local disk and
   `pam_slurm_adopt` and the commands read it through `/run/slurm/conf`.
   That moves the dependency from kronos to slurmd and atlas, so part 1 is
   still needed. The quicker alternative is `slurm_conf_symlink: false`,
   upstream's default: every host renders its own copy of `slurm.conf` from
   the template (`roles/slurm/tasks/compute.yml`); a node a run did not
   reach keeps an old copy until the next run.

### Scratch exports lost after unattended upgrades (incident 2026-12-09)

What happened: from about 06:00 on 2026-12-09, gaia logged once per second

```
NFS: state manager: check lease failed on NFSv4 server <node> with error 13
```

for eudoxus, euctemon, galileo and aristarchus. Copies from gaia to
`/mnt/processing/<node>` on those nodes hung or failed. herakles, alanturing
and ptolemaeus showed the same message that morning but recovered by
themselves. eudoxus and galileo had been broken in the same way before the
2026-12-07 reboot.

Why: every node runs Ubuntu's unattended-upgrades from
`apt-daily-upgrade.timer`, daily between 06:00 and 07:00 (random delay).
That morning it upgraded sssd, dbus and libc6. After libc6, nearly every
service on the node was restarted at the same moment, among them
`nfs-server`, `systemd-resolved` and `systemd-networkd`, but also `slurmd`,
`munge`, `docker` and `nvidia-persistenced`. The restarts are most likely
needrestart's (the pattern fits: after each library upgrade, the services
that still use the old copy), but its own log lines were not found.
`nfs-server` starts with `exportfs`, which resolves the hostnames in
`/etc/exports`. DNS was down at that instant, so on eudoxus (06:12:31):

```
exportfs: Failed to resolve gaia
```

The export to gaia was skipped. The node then refuses every RPC from gaia's
address, which the Linux client reports as `EACCES` (error 13); its state
manager retries every second forever. Nothing re-reads `/etc/exports` until
`exportfs -ra` or a reboot. `exportfs -v` on the four failing nodes showed no
`/processing` export; the other five listed `gaia.rhpc.nki.nl(...)`.
herakles, alanturing and ptolemaeus recovered because nfs-server restarted
there once more later that morning, with DNS up.

Checks that ruled things in and out:

- A restart of `nfs-server` alone on hamilton, with gaia holding a file open
  on its share and DNS up, broke nothing: a restart by itself is harmless.
- A reboot never shows it: at boot nfs-server starts after the network.
  It needs an nfs-server restart while DNS is down, mid-uptime.
- Kerberos is not involved, although the logs suggest it. gaia's `rpc-gssd`
  logs `No credentials found for connection to server <node>` at boot and
  the nodes' `rpc-svcgssd` fails (`No key table entry found matching nfs/@`)
  on every nfs-server start. That is the client trying Kerberos for the
  NFSv4 lease and falling back to `sec=sys`, as it always has. All hosts
  have a `host/` keytab (realm join); no node has an `nfs/` key, although
  the KDC has stale `nfs/<node>` principals for all scratch nodes except
  herakles. Harmless as long as nothing mounts with `sec=krb5*`.

Recovery: `exportfs -ra` on the affected nodes. gaia's client gets in at its
next retry; no remount. A copy that was running at the time may still fail
with an I/O error (the node discarded gaia's open state) and need a restart.

Fix and open points:

1. **Exports by IP address (deviation 54).** No DNS needed when nfs-server
   starts. `--check --diff` clean on 2026-12-09; real run pending. Apply with
   `-l scratch-node`, so the mount play (`mount -a` on gaia) does not run.
2. **Open: what unattended upgrades may restart on the compute nodes.**
   With the exports fixed, a restart of `nfs-server` only pauses gaia's I/O
   for the NFSv4 grace period (about 90 s). Still restarted under running
   jobs: `slurmd`, `munge`, `docker`, `nvidia-persistenced` (it turned
   persistence mode off on all GPUs of eudoxus for a moment) and the network
   stack. Options: needrestart in list mode (`$nrconf{restart} = 'l';`,
   services keep old libraries until the monthly reboot, including network-
   facing ones like `sshd`), or keep automatic restarts and exclude the
   job-critical services with `$nrconf{override_rc}{qr(^slurmd)} = 0;` and
   so on in `/etc/needrestart/conf.d/`. Either way, an nrpe check on
   `needrestart -p` shows pending restarts. Not decided.
3. **Seen in the same logs, unrelated:** rsyslog rejects
   `/etc/rsyslog.d/99-slurm.conf` (`input module name 'imfile' is unknown`,
   `parameter 'Tag' not known`), so the Slurm log files are probably not
   forwarded to atlas. sssd warns that its responders are both
   socket-activated and listed in `services` in `sssd.conf`.

### Maintenance day 2026-10-05

Superseded 2026-09-30: the maintenance is a clean reinstall on Ubuntu 24.04
with a fresh Slurm 26.05.4, so the in-place steps planned here (the
one-off grub fix, the vault/munge rollout onto running nodes, the stepped
23.02 -> 24.11 -> 26.05 upgrade, the docker upgrade on gaia and eudoxus,
podman-docker on herakles) no longer apply. The order of work is in
`docs/kosmos/reinstall-runbook.md`. What remains of the items in this
section: the first full run of
`playbooks/slurm-cluster.yml` on freshly installed nodes. atlas is in the
Kerberos realm (2026-10-07).

### Slurm role (commit c9d86ffc)

- Fixed 2026-09-08 (deviation 14): the `# TODO create this as a fact` block
  (joren, 2024-06-04) that built the partition-to-nodes map with Jinja dict
  tricks is gone; the template reads the `partition_<name>` inventory groups.
- `roles/slurm/templates/etc/localgroups` (admin groups `sudo`,
  `teuwen-sudoers`) and `prolog.d/50-create-scratch` (`/processing` path)
  hardcode site values inside the role, as on master. Candidates for
  variables in `config/group_vars`.

### Facts gathering (commit 00ae45d2)

- `playbooks/slurm-cluster/slurm.yml` used to start with `hosts: all` and a
  pre_task that `setup`s every member of `groups['all']` when
  `ansible_default_ipv4` was missing (so `--limit` still SSHes to atlas and
  kosmos, and a bare `setup:` still ran the mount collector on gaia).
  **Fixed:** first play is `hosts: slurm-node` with `roles: [facts]`.
  Before rendering slurm.conf, the play that owns the
  template then runs `setup`/`local` over `groups['slurm-node']`
  (`roles/facts/tasks/gather-slurm-nodes.yml`) because the template walks
  every compute node. With `slurm_conf_symlink: true`, that is the controller
  play: only the controller renders the shared file, while login and compute
  nodes link to it. Without the shared file, the configure play gathers the
  facts before misc nodes render their local copy. The gather is tagged
  `config`, including the dynamically included task, so it also runs with
  `--tags config`. A `--limit gaia` run in symlink mode neither gathers the
  whole cluster nor renders slurm.conf. Login is not a facts target.
  `docs/kosmos/render-slurm-conf.yml` stays a helper and is not part of
  deploy.
- Implicit gather is `gather_subset = min` in `ansible.cfg`. Group_vars
  `ansible_gather_subset` does not override a cache-miss gather of `all`.
  Site facts stay in `ansible_local` via `roles/facts` (always refresh on
  the slurm.conf path, not the 24 h cache). Explicit `setup:` still
  defaults to `all`; the role's post-copy task uses `!all`/`!min`/`local`,
  same as `gather-slurm-nodes.yml`. `memory.fact` reports integer
  `memtotal_mb` and `total_mb` (95% of MemTotal). `topology.fact` lists
  GPUs by the same PCI classes as `gpus.fact`. NHC `nhc.conf.j2` uses
  `memtotal_mb` for the physmem window and no longer loops
  `ansible_interfaces`. `create_mounts.yml` does not gather facts because
  its role does not consume any.

### NFS mounts (chunk 4a)

- `roles/create-mounts/tasks/main.yml` hardcodes the kronos and rhea export
  list and mount options inside the role. Upstream's `nfs` role takes the same
  information from `nfs_mounts` in `config/group_vars`; moving it there would
  keep site data out of role code. If that happens, `nfs-client.yml`
  (currently off, `slurm_enable_nfs_client_nodes: false`) replaces both this
  role and `playbooks/generic/nfs-general.yml`, which today is the only thing
  that installs `nfs-common`. Until then both stay.
- Fixed: `playbooks/slurm-cluster/create_mounts.yml` now targets the existing
  `slurm-cluster` parent group and invokes only the mount role. Its unused
  minimal/custom fact gathering and debug dump are gone, as is the warning
  for the commented-out `outside` group.
- `playbooks/slurm-cluster/mount_scratch_disks.yml` runs `mount -a`
  unconditionally on every run (always reports "changed"). Its `exportfs`
  runs only when `/etc/exports` changes since deviation 54 (2026-12-09).

- **Potential follow-up, shared mounts:** move the ten kronos/rhea mount
  definitions and their common options into structured site variables in
  `config/group_vars/slurm-cluster.yml`. First keep the existing
  `blockinfile` marker and render the same block from those variables, so site
  data leaves the role without changing fstab. Later the upstream `nfs` client
  role could replace both the custom role and `nfs-general.yml`; it already
  installs `nfs-common`, creates mount points and uses the mount module. Set
  `nfs_client_group: slurm-cluster` then, because atlas and kosmos also receive
  the mounts, and preserve every current source, target and option.
- **Potential follow-up, fstab migration:** removal of the existing
  `# ANSIBLE MANAGED BLOCK` needs an explicit migration. Do not leave the old
  block and individual mount entries under two managers. Check mode does not
  apply a block removal before later tasks inspect fstab, so review the complete
  diff for duplicate or missing `/sw`, `/home`, `/data/groups/*` and
  `/mnt/{kronos,rhea}/*` entries (rhea projects is `/mnt/rhea/projects` since
  2026-11-09). Keep this separate from the Slurm upgrade.
- **Potential follow-up, scratch mounts:** generate a managed exports block
    from `mount-scratch` so removed clients disappear from `/etc/exports`
  (partly done in deviation 54: exports by IP, `exportfs -ra` only when the
  file changes; a removed client's line still stays), and manage one mount entry per 
  `scratch-node` instead of running `mount -a`. Preserve `/processing` and
  Gaia's `/mnt/processing/<node>` layout. Validate both inventory groups and
  every generated host/path before changing either system file. This is a
  separate change from the shared kronos/rhea mounts.
- Before widening the limit, check the shared-mount change separately on gaia,
  atlas (`-K`) and kosmos, and check the scratch change separately on gaia and
  `scratch-node`, always with `--check --diff`. Check mode cannot prove NFS
  reachability or a command-only mount/export action; those remain
  maintenance-window validation items.

### nvtop and motd (chunk 4b)

- **Fixed 2026-09-08 (deviation 15).** `roles/nvtop` cloned the Syllo/nvtop
  GitHub repository with `update: yes` and built whatever HEAD was that
  day; nodes ended up on different checkouts (gaia `3.1.0-100-gf901275`,
  all others `3.1.0-9-g0316ce1`, all reporting 3.1.0) and the cmake / make
  install tasks reported "changed" on every run. Now: `nvtop_version`
  (role default `3.3.2`, the newest release, 2026-02-08; builds with the
  nodes' cmake 3.22) is checked out as a tag, and the whole build is
  skipped when `nvtop --version` already reports that version, so the role
  is idempotent and check mode shows the truth. Reason the role exists:
  Ubuntu 22.04's packaged nvtop is 1.2.2, too old for current GPUs. The
  first real run of `nvtop.yml` rebuilds nvtop on the nine GPU nodes
  (maintenance day).
- Fixed 2026-09-08 (deviation 15): `playbooks/slurm-cluster/nvtop.yml`
  set a `has_gpus` fact that nothing read, so nvtop was also built on
  gaia. The role is now included only when the fact is set; gaia keeps
  the 3.1.0 binary it has and is otherwise left alone.
- `roles/motd/templates/50-landscape-sysinfo.yml.j2` is a verbatim copy of
  Ubuntu's old, pre-caching `50-landscape-sysinfo` script with no site
  content. On all ten nodes that path is now a symlink to
  `/usr/share/landscape/landscape-sysinfo.wrapper`, the newer caching
  version (LP #1893716). The role replaced the symlink with the older
  script on every run. **Fixed 2026-09-08:** the sysinfo task and template
  are gone, the role only installs the header. The "disable current motd"
  task chmods regular files only, so the symlink keeps working; on a node
  where the file is still a regular file (pre-2026 landscape-common) it
  gets disabled until the package updates.
- **Superseded 2026-09-16 (deviation 17).** Measured on kosmos: pam_motd
  runs `run-parts /etc/update-motd.d` on every ssh login, before the
  shell. Of the three executable scripts, `00-header` took 0.07-0.25 s,
  all of it in fifteen `$(tput ...)` colour variables that nothing used;
  `50-landscape-sysinfo` took 0.45-0.55 s (Python/Twisted startup) on
  every login where the caching wrapper did not short-circuit, which is
  most logins; `91-contract-ua-esm-status` took 0.003 s. Now: the colour
  lines are gone from the header template; `roles/motd/files/50-sysinfo`
  is a shell script that prints the same block as landscape-sysinfo from
  `/proc`, `df`, `who` and `hostname` in 0.05 s (tested on kosmos,
  shellcheck clean); the role installs it at mode 0755 and sets
  `50-landscape-sysinfo` to mode 0000 instead of deleting it (the chmod
  follows the symlink onto the package's wrapper; a landscape-common
  upgrade restores 0755 there and recreates the symlink either way, so the
  role has to be rerun after such an upgrade). The `find ... chmod`
  command task is replaced by `find` + `file` with an exclusion list
  (`motd_keep_executable`, default `91-contract-ua-esm-status`) so the
  role is idempotent and no longer disables its own files or the ESM
  status script on each run. Decided not to remove landscape-common.

### Apptainer (chunk 4c)

Ported as on master because nothing in 26.07 has the same name, but this
area has several leftovers that need a decision (update or remove).

- **Version drift, and the role fails on the drifted nodes. Fixed
  2026-09-30 (deviation 22).** The role pinned 1.3.3, and eight of ten nodes
  ran exactly that. gaia ran 1.4.0 (a .deb installed by hand) and aristarchus
  1.5.3 from the Apptainer PPA (`ppa:apptainer/ppa`, so it moved with every
  `apt upgrade`). The role installed with `apt: deb:` without
  `allow_downgrade`, so on those two nodes it failed with "A later version is
  already installed". Now: `apptainer_version: "1.5.4"` and its sha256 in
  `config/group_vars/slurm-cluster.yml`, the download is checksummed (and
  runs in check mode so check runs compare versions), and the install
  downgrades a newer package. The PPA is not used: it is what drifted, and
  Launchpad drops superseded versions, so an exact pin would break.
- **Two container runtimes on the nodes.** Besides apptainer, every node
  (not only gaia) still has Singularity 3.7.1 in
  `/usr/local/bin/singularity` (config under `/usr/local/etc/singularity`)
  and Go 1.20.6 under `/opt/go`, both left by DeepOps' `singularity_wrapper`
  role before apptainer arrived. Apptainer ships its own `singularity`
  alias, so the old binary is shadowed only if `/usr/bin` wins in `PATH`.
  Candidate for removal once nobody depends on it.
- **Wired into the top-level playbook (deviation 22).** `playbooks/slurm-cluster.yml`
  runs `container/apptainer.yml` on `slurm-node` when
  `slurm_cluster_install_apptainer` is true (site config: yes). The login node
  (kosmos) and the controller do not get it; the playbook's own default
  hostlist is `slurm-node` too. To add kosmos, change the hostlist to
  `slurm-node:slurm-login` in both places.
  (Singularity install is off since deviation 6; upstream's singularity
  playbook is broken in 26.07 anyway.)

### Spack and modules (chunk 4d, not ported)

- Fixed 2026-09-08 (8cd3fc20): the motd header no longer tells users to
  load modules with 'spack'; Spack is not installed anywhere.
- Lmod on the nodes is version 6.6 (2016), which is simply Ubuntu 22.04's
  `lmod` package. The upstream `lmod` role installs that same package on
  Debian-family hosts, so the first run changes nothing here (checked
  2026-09-08). A newer Lmod would need another source. herakles has no
  Lmod at all (see 5b).
- If Spack is rolled out later: upstream 26.07 pins v1.2.0 and installs the
  profile scripts only on the host that clones Spack (`slurm-master[0]`),
  while the install lives on shared NFS. Master's all-hosts play and zsh
  template (see deviation 5) would still be needed.

### Ansible node (found while building env-26.07)

- Deviation 0d (2026-09-08) pointed the fact cache at `~/.ansible/fact_cache`
  because `/var/tmp/ansible_cache` was `root:teu-ansible` mode 0700. The
  directory is now `770` `root:teuwen-sudoers` (mtime 2026-09-08 11:58, about
  half an hour after that commit). Reverted to `/var/tmp/ansible_cache` on
  2026-09-30. After a node OS reinstall, run with `--flush-cache`.

### Fact gathering fails on nodes with many NFS submounts (found 2026-09-04)

- On gaia, `Gathering Facts` fails with `[Errno 24] Too many open files`
  from `udevadm info ... rhea:/project-pool/network_homes/<user>`, and the
  play stops for that host. Cause: Ansible's mount-facts collector runs one
  `udevadm` per mount entry in a thread pool of `min(mounts, cpu_count)`
  threads. gaia has 256 CPUs and 300+ mounts (273 NFSv4 submounts under
  `/projects`, now `/mnt/rhea/projects`, one per project dataset touched,
  plus one per user home: rhea exports with crossmnt), and the ssh
  session's soft `nofile` limit is
  1024. The other nodes have ~50 mounts and are fine. The count fluctuates
  with user activity (submounts expire after `nfs_mountpoint_timeout`, 500 s,
  when unused), which is why the same step can pass at one moment and fail
  ten minutes later. **Not an upgrade regression:** ansible-core 2.16 in the
  old env fails identically. slurm.conf uses only the custom facts
  (`ansible_local`). NHC `check_hw_physmem` uses
  `ansible_local.memory.memtotal_mb` (±5% of MemTotal) and the
  commented `check_hw_eth` loop is gone.
- Fix: `gather_subset = min` in `ansible.cfg` (see Facts gathering).
  Explicit `setup:` still defaults to `all` unless the task passes
  `gather_subset` (the facts role already does `!all`/`!min`/`local`).
  Raising the soft `nofile` limit (e.g. `/etc/security/limits.d/90-nofile.conf`
  with `* soft nofile 65536`; hard is already 1048576) is still needed
  for unfiltered `setup` and ad-hoc `-m setup`. Nothing in the repo
  manages limits today. A udevadm / Errno 24 failure is an explicit
  `setup` without `min`/`local`.

### Top-level playbook wiring (chunk 4e)

- **Inline `hostlist=` on `import_playbook` is ignored (found
  2026-09-08).** `playbooks/slurm-cluster.yml` has three lines of the form
  `import_playbook: x.yml hostlist=slurm-node` (container registry, line 31;
  `nvidia-dcgm.yml`, line 78; `nhc.yml`, line 82). ansible-core 2.17 keeps
  only the file name and drops the rest, so those playbooks fall back to
  their `hosts: all` default: `--list-hosts` shows the NHC and DCGM plays on
  all twelve hosts, including atlas and kosmos. (DCGM is still off on atlas
  through its host_vars; NHC is not.) The registry playbook is gated off by
  `slurm_enable_container_registry: false`. Same lines in upstream 26.07,
  so an upstream bug. The `vars: hostlist:` form used elsewhere in the file
  works. Never showed in testing because every check run used
  `--limit slurm-node`. **Fixed 2026-09-08:** the three lines use the
  `vars:` form; `--list-hosts` now shows NHC and DCGM on slurm-node and the
  registry on slurm-master.
- `bootstrap-ssh.yml` and `bootstrap-sudo.yml` are disabled by commenting
  them out in `playbooks/slurm-cluster.yml`, as on master (joren,
  2024-06-05). Decided 2026-09-04: keep both disabled. ssh to the compute
  nodes works through Kerberos and sudo stays password-protected (`-K`),
  which is sensible for a shared cluster.
- `playbooks/slurm-cluster/mount_scratch_disks.yml` is not in the top-level
  playbook on master either; it only runs when someone runs it by hand.
  `playbooks/container/apptainer.yml` is, since deviation 22.

### Inventory and host_vars (chunk 5a)

- **Fixed on this branch, still open on master: no default partition after
  the phase-out.** `partition_settings` marked `rtx2080ti_sm` as the default
  partition, but since e812a659 (2026-09-03) no active node in the
  inventory belongs to it (plato, schrodinger, carlos are commented out).
  The slurm.conf template only emits partitions that have nodes, so the next
  render on master produces a slurm.conf with no `Default=YES` partition and
  jobs submitted without `-p` are rejected. The live config on gaia still has
  the old layout with `rtx2080ti_sm` as default. This branch moves
  `default: true` to `rtx2080ti` (alanturing, hamilton), the closest match to
  the old default: the smallest GPU partition, so a forgotten `-p` lands
  somewhere cheap. Tell users, and update any documentation that names the
  default partition, before the first real Slurm run.
- **Fixed 2026-09-08 (deviation 14), still present on master:**
  `slurm_def_mem_per_cpu` and `slurm_max_job_timelimit` in
  `config/host_vars/*` were dead: the slurm.conf template reads both only
  from `partition_settings[<partition>]`, and Slurm has no per-node form of
  either (galileo's 3800 could never differ from the 7000 of its a6000
  partition mates). They were the first draft of the site config
  (f81872c5), superseded the same day by `partition_settings`. The comment
  above `partition_settings` ("individual nodes can overwrite settings in
  host_vars") was wrong for the same reason. On this branch the keys are
  gone, partition membership is an inventory group per partition, and the
  README describes how to add or remove a node.
- The commented hosts in the `partition_rtx2080ti_sm` inventory group
  describe phased-out nodes; remove once the nodes are gone for good.
  `config/host_vars/{carlos,plato,schrodinger}` held only `gpu_topology`
  overrides that no template reads; removed 2026-09-30 (deviation 21). mariecurie and the `p6000`
  partition were removed 2026-09-29 (dropped with the reinstall).

### Site config (chunk 5b)

- **Nodes are not uniform: each one reflects the playbooks that were run by
  hand when it was last (re)provisioned.** Master's top-level
  `playbooks/slurm-cluster.yml` has not run on current Ansible for years
  (`include:` syntax), so admins ran individual playbooks, and skipped
  different ones on different nodes. Verified on the nodes 2026-09-04:
  - **herakles** was provisioned with the master roles on 2024-07-06/07
    (commit 5dce9a27): custom facts, Slurm built under
    `/opt/kosmos-cluster/build`, site prolog/epilog scripts, enroot,
    apptainer 1.3.3 (the role's pin), nvtop, motd, rsyslog forwarding, the
    fstab mount block, slurm.conf symlink. Never run against it: `nhc.yml`
    and `nvidia-dcgm.yml`, so it has no NHC and no DCGM although site config
    enables both. Consequence today: the shared slurm.conf sets
    `HealthCheckProgram=/usr/sbin/nhc`, which does not exist on herakles, so
    it is the only compute node whose health checks cannot run. A full run of
    the new branch would install both, which is the intended state. It also
    has no `lmod` package (`lmod.yml` never ran) and no docker-ce: it is the
    only node without it. Instead `podman-docker` (installed by hand
    2025-08-07) owns `/usr/bin/docker`. See the docker item below for why
    that matters.
  - **eudoxus** (provisioned 2024-08): node exporter and dcgm exporter both
    active as of 2026-09-08 (an earlier note found the node exporter
    inactive; that is stale). **aristarchus**: node exporter unit `failed`,
    dcgm exporter inactive. All other GPU nodes run both; gaia (CPU-only)
    runs the node exporter.
  - **docker-ce comes with the monitoring section, on every host (corrected
    2026-09-08).** `prometheus-node-exporter.yml` and
    `nvidia-dcgm-exporter.yml` each import `container/docker.yml`, whose
    hosts default to `all`; the top-level playbook imports both without a
    hostlist, gated only by `slurm_enable_monitoring: true`, and
    `docker_install: yes` is set in `config/group_vars/all.yml`. So a full
    run of `playbooks/slurm-cluster.yml` installs docker-ce on all twelve
    hosts, including atlas and kosmos. Same wiring on master. That is how
    nine of ten nodes got docker-ce (the earlier note blamed hand runs).
    Consequences: on herakles the install fails, because docker-ce-cli
    neither conflicts with nor replaces podman-docker and dpkg refuses to
    overwrite `/usr/bin/docker`; on gaia and eudoxus (held at 26.1.2)
    kubespray's pin upgrades docker to 28.3. **Decided 2026-09-08:** keep
    docker and the monitoring stack (Grafana dashboards are wanted later),
    and pin the version (deviation 13). **The config change is prepared, the
    run is not:** applying it restarts dockerd and with it the node and dcgm
    exporter containers on nine live nodes, so it belongs in a scheduled
    patch window, not on a running cluster. Still open: herakles must lose
    `podman-docker` before it can run the same docker-ce as the other nine,
    which is what "uniform across the nodes" requires. Until that is done,
    limit the exporter playbooks with `--limit 'slurm-node:!herakles'`, or
    skip the docker import with `-e '{"docker_install": false}'` -- note the
    JSON form: `-e docker_install=false` passes the *string* "false", which
    the playbook's `when: docker_install | default('yes')` treats as true.
  - The first `--check --diff` run of the new branch against all nodes will
    list these gaps per node; that output is the to-do list for bringing the
    nodes back in line.
- `slurm_password` / `slurm_db_password` are not in git. `group_vars` reads
  a YAML file whose path is `KOSMOS_SLURM_SECRETS_FILE` (unset or
  unreadable → play fails). See `docs/kosmos/slurm-secrets.md`. Role
  defaults still contain the DeepOps placeholders; site group_vars overrides
  them when the file is present (deviation 30).
- Decisions, not defects: NHC runs with the role's default `nhc.conf`
  template (the example recommends a site `nhc_config_template`).
- **Superseded 2026-10-07 (deviation 45): the paragraph below is wrong.**
  The group *is* consulted: `slurm_monitoring_group` is a group var and is
  not visible when the play's hosts are templated, so `slurm-metric` (empty)
  wins and `slurm-cluster.yml` installs no server stack. Original text:
- **Correction (2026-09-08): the monitoring server side is not inert.** An
  earlier note said the empty `[slurm-metric]` group means no Prometheus,
  Grafana or Alertmanager get deployed. That group is never consulted: the
  top-level playbook passes
  `hostlist: "{{ slurm_monitoring_group | default('slurm-metric') }}"` and
  site config sets `slurm_monitoring_group: "slurm-master"`, so a full run
  installs Prometheus, Grafana, Alertmanager and the slurm exporter on
  atlas, as docker containers. Whether they run there today is still
  unverified:
  `ansible atlas -o -m shell -a 'systemctl is-active docker.prometheus.service docker.grafana.service'`
  (`-K` if the check needs sudo).
  This matters because the node and dcgm exporters only have value if a
  Prometheus is scraping them.

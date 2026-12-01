# Ansible Role Pipeline — Plan

Nov 7, 2026 · @Aeron

## Summary

A lab of a full Ansible role delivery pipeline on Jenkins, built **CI first**. CD continues from CI's output: a tested version tag.

- **CI (Batches 0–5):** one central pipeline in repo `ansible-pipeline` tests any role repo. Role repos hold only role code, with no Jenkinsfile. Jenkins watches each role repo, checks out its code, loads the Jenkinsfile from `ansible-pipeline` (Remote Jenkinsfile Provider plugin) and runs gitleaks, yamllint, ansible-lint, Checkov and Molecule. A green `main` gets a release tag. Every gate is proven by pushing a bad commit on purpose.
- **CD:** moved on 2026-11-14 to its own plan, `~/ansible-deploy/PLAN.md`: production-style installs (kickstart, then the playbook pulled on the machine), air-gapped. CI's release tags are its input.

**Changed 2026-11-07** from the first version of this plan:

- **CI moved first.** Lab VMs moved from Batch 0 to Batch 6, because only CD needs them. (Changed again 2026-11-07, at your request: CI needs a VM too, for the PR test in Batch 4b, so VM creation starts there.)
- **Central pipeline replaces the shared library.** A role repo has nothing to edit, so the gates cannot be weakened from a role branch.
- **GitHub and the Jenkins on this workstation replace Proxmox.**
- **Gate method taken from the earlier `chrome_cis` CI work** (Obsidian vault `ci-pipeline/ansible-ci-plan.md`): break it on purpose, and record what happens. The vault notes stay as they are; this plan continues the work.

## Lab setup and decisions

| Topic | Lab choice | What it means |
| --- | --- | --- |
| Git hosting | GitHub, public repos | Branch and tag rulesets are free on public repos; no secrets are committed |
| Jenkins | Jenkins 2.580.2 already on this workstation (RPM, user `jenkins`) | Controller and builds on one machine |
| Build node | Built-in node, label `ansible` | shortcut: builds can read the controller's files; move to a separate agent before real use |
| CI pipeline | Central `Jenkinsfile` in `ansible-pipeline`; Remote Jenkinsfile Provider plugin | Role repos contain no pipeline code; a marker file (`meta/main.yml`) marks a branch as buildable |
| CI jobs | Jenkins folder `role-ci/` | One multibranch job per role; organization folder to explore later |
| Triggers | GitHub webhook relayed by smee.io to `http://localhost:8080/github-webhook/`; daily repository scan as a backup | GitHub cannot reach `localhost:8080` directly; the smee client on the workstation forwards each event (changed 2026-11-07 from 5-minute scans, at your request) |
| Tools | `/opt/ci` (Python 3.11, ansible-core 2.16) from `ci/requirements-tools.txt`, `/opt/checkov` (Python 3.11) from `ci/requirements-checkov.txt`, gitleaks 8.30.1 binary (checksum verified) | Pinned versions in the repo; Checkov is kept apart because of its dependency pins |
| Security scanner | Checkov (`--framework ansible`) | Flags insecure task settings, such as `validate_certs: false` |
| Secrets | Not handled in the lab | Only Jenkins' credentials store holds the GitHub token (`github-crendentials`) and, from Batch 6, the VM SSH key |
| Test containers | Rocky Linux 9 `ubi-init` + RHEL 9 minimal install (`@core`), rootless Podman as `jenkins` | RHEL 9 rebuild with every package in public repos, as in ansible-lockdown (was `ubi9-init` until 2026-11-14) |
| RHEL versions | 9 only | One Molecule scenario: `default` |
| Example role | `ansible-role-webserver`: nginx, custom index page, firewall port; also the template for new roles | Gives a clear smoke test later: HTTP 200 with the expected text |
| Release tags | A maintainer tags `main` by hand (`vX.Y.Z`), like ansible-lockdown | No version file to fight over; a release is a decision, not every merge (changed 2026-12-01 at your request: `VERSION` file, Version and Release stages removed) |

**Lab machines**

| Name | Purpose | Built from |
| --- | --- | --- |
| This workstation | Jenkins controller; builds run on the built-in node | Fedora, already installed |

## Pipeline flow

```text
ROLE CI · Jenkins role-ci/ · central Jenkinsfile from ansible-pipeline
  Push or PR to ansible-role-<name> ──► Secrets ──► Lint ──► Security ──► Container or VM test ──► Release tag
  (role code only, no Jenkinsfile)      gitleaks    yamllint  Checkov     branch: container        tag by hand on main
                                                    ansible-lint          PR: RHEL 9 VM
```

Batch 4b adds a **VM test** to CI after Molecule: the pull request's role runs on a short-lived RHEL 9 VM, then the VM is destroyed.

Role code is tested once, in CI. CD (`ansible-deploy`) only deploys tested tags and never re-runs role tests.

## Progress tracker

Update the Status column as each batch finishes. A batch is Done only when every one of its "Done when" checks passed. Never start a batch before the one above it is Done.

| Batch | Phase | Goal | You have at the end | Status |
| --- | --- | --- | --- | --- |
| 0 — CI foundation | CI | Jenkins builds on label `ansible` with pinned tools; a role repo with no Jenkinsfile builds from the central one | Working build node, GitHub connection, proven remote Jenkinsfile | Done (2026-11-07) |
| 1 — Template role | CI | `webserver` role passes Molecule by hand | `ansible-role-webserver` with Molecule | Done (2026-11-07) |
| 2 — Central pipeline | CI | Every push and PR to the role runs the gates | Central `Jenkinsfile`, `role-ci/ansible-role-webserver` | Done (2026-11-07) |
| 3 — Gate drills | CI | Every gate catches a real bad commit | Drill table with real output in `docs/ci/evidence.md` | Done (2026-11-07) |
| 4 — Release and merge gate | CI | Green `main` produces a tag; red code cannot merge | Tag `v0.1.0`, GitHub rulesets | Done (2026-11-07); red-PR and tag-move checks not run, at your request |
| 4b — PR test on a VM | CI | Every pull request also runs the role on a real RHEL 9 VM | Molecule `vm` scenario, one short-lived VM per build, required check | Done (2026-11-09); VM-only failure and red/aborted cleanup not run, at your request |
| 5 — Any role, zero setup | CI | A second role gets CI without pipeline edits; CI docs done | Second role green, CI README and guides | Done (2026-11-10); `Jenkinsfile` change reaching both roles waits for the next real change |
| 5b — Container like the VM | CI | Real roles pass the container test; roles bring their own play and site variables | Rocky Linux 9 container with the RHEL 9 minimal install; `ci/` folder in the role; scenarios `container`, `vm`, `shared` | Done (2026-11-13); Rocky image, VM path and a role `ci/` folder not yet run in Jenkins; k3s closed at your request (2026-11-14), not run |
| 6–10 — CD | CD | — | — | Moved to `~/ansible-deploy/PLAN.md` (2026-11-14) |
| 11 — Wrap-up | CI | Guides, lessons, next steps | READMEs + next-phase list | Guides done; lessons not started |

## How to work with Claude Code

Point Claude Code at this file with the prompt below. Start a new prompt at each batch, changing the last line.

**Rules for Claude Code**

- One batch at a time, in order; never build ahead.
- Propose the steps and the file list before writing anything, and wait for an OK.
- Ask for missing facts (usernames, URLs, paths) instead of guessing.
- No secrets in any repo. Only the Jenkins credentials store holds tokens and keys.
- Role repos never contain pipeline code; pipeline changes go to `ansible-pipeline`.
- CI and CD stay in separate repos and separate Jenkins folders; CD never re-runs role tests.
- The user runs workstation admin commands, Jenkins UI steps and lab tests; Claude Code gives exact commands and reviews the output.
- End every batch by running its "Done when" checks and showing the output. Terraform changes always go plan → approval → apply through Jenkins.

**Prompt to paste**

```text
You are helping me build a lab of the Ansible role delivery pipeline in docs/PLAN.md:
CI (central Jenkinsfile, role repos without pipeline code); CD is in ~/ansible-deploy/PLAN.md. Jenkins on this workstation, GitHub,
one example role "webserver", RHEL 9 golden-image VMs on local KVM for the PR test, Checkov, no secrets yet.
We work batch by batch, Batch 0 to Batch 11, never skipping ahead.
For the current batch:
1. Restate its goal and list anything you need from me.
2. Give me the step-by-step plan and the files you will create or change.
3. Wait for my OK, then build it one step at a time.
4. Walk me through every "Done when" check and show the results.
5. Update the batch's Status in the tracker in docs/PLAN.md, then name the next batch.
Current batch: Batch 0.
```

## Batch 0 — CI foundation

**Goal:** Jenkins on this workstation builds on label `ansible` with pinned tools, the `jenkins` user runs systemd containers with rootless Podman, and a role repo **without a Jenkinsfile** is built automatically from the central `Jenkinsfile`.

**Steps**

- [x] Create public GitHub repos `ansible-pipeline` (this folder) and `ansible-role-webserver` (local folder `/home/bunny/ansible-role-webserver`, next to this one, not inside it). The role repo starts with only `README.md` and `meta/main.yml`, enough to test the marker file.
- [x] Write `ci/requirements-tools.txt` with pinned `ansible-core`, `ansible-lint`, `yamllint`, `molecule`, `molecule-plugins[podman]` and `checkov`, for a Python version all of them support.
- [x] Workstation admin: subuid/subgid ranges and `loginctl enable-linger` for `jenkins`; the `/opt/ci` and `/opt/checkov` virtualenvs; the gitleaks binary, pinned and checksum verified.
- [x] Jenkins plugins: Pipeline, Git, GitHub Branch Source, Remote Jenkinsfile Provider, Credentials Binding, Timestamper, Pipeline Stage View, JUnit.
- [x] Built-in node: label `ansible`.
- [x] Reuse credential `github-crendentials` (Username with password, fine-grained token `jenkins-laptop`, expires 2027-01-10): add each role repo to the token's repository access (`ansible-pipeline` is not needed: any token can read a public repo, and statuses go only to role repos). Permissions already set: Contents, Metadata and Pull requests read; Commit statuses read/write.
- [x] Folder `role-ci/`.
- [x] Spike `Jenkinsfile` in `ansible-pipeline`: one stage that prints the repo, branch and commit it was given, the tool versions, and boots a `ubi9-init` container with systemd.
- [x] Multibranch job `role-ci/ansible-role-webserver`: GitHub source with `github-crendentials`, build mode "by Remote Jenkins File Plugin", marker file `meta/main.yml`, Jenkinsfile from `ansible-pipeline` branch `main`, build triggered by the webhook, with a daily scan as a backup.
- [x] smee: a channel at smee.io, the smee client forwarding it to Jenkins as a user service, and a webhook on each role repo pointing at the channel.

**Done when** (all checks run inside a Jenkins build, so they prove the real build context)

- A push to `ansible-role-webserver`, which has no Jenkinsfile, starts a build by itself within seconds, through the webhook, and its console shows the central `Jenkinsfile` running on the role's code.
- That build prints the versions of `ansible-core`, `ansible-lint`, `yamllint`, `molecule`, `checkov`, `gitleaks` and `podman`, matching `ci/requirements-tools.txt`.
- In that build, a `ubi9-init` container reports `systemctl is-system-running` as `running` or `degraded`, as user `jenkins`.
- A branch without `meta/main.yml` is not built.
- The role commit shows a Jenkins status on GitHub.

**Watch out:** rootless Podman for a system service user needs subuid/subgid entries (none exist for `jenkins` on 2026-11-07) and a runtime directory (`XDG_RUNTIME_DIR=/run/user/<uid>`, created by linger). Prove systemd containers here, not in Batch 2. If the plugin cannot do the marker file or remote Jenkinsfile on this Jenkins version, fall back to a two-line Jenkinsfile in each role that loads the pipeline from `ansible-pipeline`, and record why.

## Batch 1 — Template role `webserver`

**Goal:** a small, real role that passes Molecule by hand, before Jenkins is involved. It is also the template that new roles are copied from.

**What the role does:** installs nginx, writes an index page showing `webserver_message`, opens `webserver_port` in firewalld, and enables and starts nginx.

**Steps**

- [x] Scaffold `ansible-role-webserver` (`ansible-galaxy role init`), keeping only the folders the role uses.
- [x] `defaults/main.yml`: `webserver_port: 80`, `webserver_message: "Hello from the lab"`, `webserver_manage_firewall: true`.
- [x] Tasks: install nginx, own server block `/etc/nginx/conf.d/webserver.conf` listening on `webserver_port`, page `/usr/share/nginx/html/webserver.html`, firewalld port (only when `webserver_manage_firewall`), service enabled and started, handler to reload nginx. **Changed 2026-11-07:** the package owns `index.html` (a symlink to its test page), so the role writes its own page and server block instead; this also makes nginx listen on `webserver_port`, not only the firewall.
- [x] `meta/argument_specs.yml`: `webserver_port` int, `webserver_message` str, `webserver_manage_firewall` bool.
- [x] Molecule `default` scenario: 1 × `ubi9-init` with systemd; `webserver_manage_firewall: false` there, since containers have no firewalld.
- [x] Verify play: nginx running, port listening, page contains the message.
- [x] `VERSION` file containing `0.1.0`.

```yaml
# molecule/default/molecule.yml (shape)
driver:
  name: podman
platforms:
  - name: webserver-ubi9
    image: registry.access.redhat.com/ubi9/ubi-init
    command: /usr/sbin/init
    systemd: always
provisioner:
  name: ansible
  inventory:
    group_vars:
      all:
        webserver_manage_firewall: false
verifier:
  name: ansible
```

**Done when**

- `molecule test` passes on the workstation with the `/opt/ci` tools, including the idempotence step (second run: 0 changed).
- `yamllint .`, `ansible-lint --profile production` and `checkov -d . --framework ansible` are clean on the role.

**Moved (2026-11-07):** "run the role against the hardened `lab-stg-01`" moved to Batch 7, the first batch with a VM. (Covered since by the PR VM test, Batch 4b.)

**Watch out:** on the hardened image, a non-standard port needs an SELinux port label (`community.general.seport`). Keep port 80 for the lab.

## Batch 2 — Central pipeline, happy path

**Goal:** every push and pull request to a role repo runs the same gates, defined once in `ansible-pipeline/Jenkinsfile`.

**Stages, cheapest first**

| # | Stage | Command | Fails on |
| --- | --- | --- | --- |
| 1 | Secrets | `gitleaks git -v --redact --log-opts=HEAD` | Any finding |
| 2 | YAML lint | `yamllint -f parsable .` | Errors |
| 3 | Ansible lint | `ansible-lint --profile production` | Any violation |
| 4 | Security | `checkov -d . --framework ansible --skip-download` | Failed checks |
| 5 | Molecule | `molecule test --all` | Converge, idempotence or verify fails |
| 6 | Release | Batch 4; `main` only | — |

`--log-opts=HEAD` scans only the branch being built; by default gitleaks scans every ref in the checkout (found in the `chrome_cis` spike).

**Steps**

- [x] Replace the spike `Jenkinsfile` with the stages above: `agent { label 'ansible' }`, `/opt/ci` activated, timeout, `disableConcurrentBuilds()`, unique Molecule names per build (`MOLECULE_RUN_ID`), `post { always }` cleanup.
- [x] ~~Default `.yamllint`, `.ansible-lint` and `.gitleaks.toml` in `ansible-pipeline/ci/`~~ **Changed 2026-11-07:** no central configs. Each tool already picks up a role's own config file from its root, and without one its built-in defaults apply, the same for every role. Central copies would need a second checkout in every build. Add one only when the Batch 3 drills show a shared rule is needed.
- [x] Archive the gitleaks and ansible-lint SARIF reports and the Molecule output as build artifacts.

**Done when**

- A push to a branch runs all stages and is green.
- A pull request runs all stages and is green, and GitHub shows the status on the PR.
- The reports are archived on the build.

## Batch 3 — Gate drills: break it on purpose

**Goal:** every gate has caught a real bad commit. A gate that stays green when it should go red is a gap; fix it with the smallest change and re-push the same bad commit.

**Each round:** predict the stage that fails → push the bad commit on branch `drill/NN-name` → read the real result → fix any gap → re-push the same commit → record it in the drill table in `docs/ci/evidence.md`.

One drill per gate or behaviour, no repeats (changed 2026-11-07: trimmed from 19 to 8 at your request).

| # | Break | Proves | Predicted | Status |
| --- | --- | --- | --- | --- |
| 1 | Wrong YAML indentation | YAML lint | YAML lint red | Done: as predicted |
| 2 | Typo in a module name | Ansible lint syntax-check | Ansible lint red | Done: gap found (Molecule caught it, not lint); fixed with a static `import_role` in `converge.yml` |
| 3 | `shell: yum install -y nginx` | Ansible lint rules | Ansible lint red | Done: as predicted (3 rules) |
| 4 | Fake private key, then deleted in a second commit | Secrets scans history, not only the last commit | Secrets red on both pushes, value redacted. Fix: drop the commit, force-push | Done: as predicted; GitHub push protection did not block the key |
| 5 | `get_url` with `validate_certs: false` | Security (Checkov) | Security red | Done: as predicted (`CKV_ANSIBLE_2`) |
| 6 | Change the page text without updating verify | Molecule verify | Molecule verify red | Done: as predicted |
| 7 | Task with `changed_when: true` | Molecule idempotence | Molecule idempotence red | Done: as predicted |
| 8 | Role branch adds its own `Jenkinsfile` that skips every stage | Role repos cannot change the pipeline | Ignored: the central pipeline still runs | Done: as predicted |

**Dropped, with reason:**

- Undefined variable: Molecule converge red is already shown by drill 2 before its fix.
- `file` without `mode`, `dnf` with `disable_gpg_check`, fake token in `README.md`: same gate and same tool as drills 3, 5 and 4.
- Branch without `meta/main.yml`: proven in Batch 0.
- `yum_repository` with `gpgcheck: false`: Checkov missed it in the earlier laptop spike (not re-run here); recorded as a known limit, not a drill.
- Abort during Molecule: skipped at your request; Molecule's own cleanup after a failure is shown in drills 6 and 7, and `post { always }` runs `molecule destroy --all` in every build.
- Known limit, found 2026-11-07 (local ansible-lint run): `command-instead-of-module` lists `yum` but not `dnf` or `apt`, so `command: dnf install -y nginx` with `changed_when: false` passes lint. PR review catches it for now; revisit a custom rule in Batch 5.
- `.gitleaksignore` false positive, docs-only builds, missing tool or unreachable image: setup procedures or optimisations, not something a gate catches.

**Done when:** drills 1–8 have real results in `docs/ci/evidence.md`, every gap has a fix proven by re-pushing the same commit. Drill branches stay on GitHub as evidence (changed 2026-11-07: kept, not deleted, at your request).

## Batch 4 — Release tags and merge gate

**Goal:** a green `main` produces a version tag that is never moved, red code cannot reach `main`, and the tag is the only thing CD may deploy.

**How it works:** (changed 2026-11-09: `main` now runs Release only, see the table in Batch 4b; the first version follows) on `main`, the gates run again, then the Release stage. Running the gates on `main` too avoids a lesson from `chrome_cis`, where the job's first scan tagged untested code on `main`. Release reads `VERSION`, fails unless it is `X.Y.Z`, and creates and pushes `v<VERSION>` if that tag does not exist. If the tag exists, it skips with a message and the build stays green.

**Steps**

- [x] Add the Release stage to the central `Jenkinsfile` with `when { branch 'main' }`.
- [x] `Version` stage on every build, right after Secrets (added 2026-11-07: with the check only in Release, a PR with a bad `VERSION` built green, could merge, and then turned `main` red).
- [x] Jenkins pushes tags over HTTPS with `github-crendentials`; give the token Contents read/write on the role repos.
- [x] GitHub branch ruleset on `main`: pull request required, check `continuous-integration/jenkins/pr-head` required with "branches up to date before merging", no force push, no deletion, no bypass. **Decided 2026-11-07:** `pr-head` + up to date, not `pr-merge`: no job change, and an up-to-date PR head is exactly what gets merged. Not `branch`: branches with an open PR are not built as branches (Batch 3 drill 2 note).
- [x] `ansible-pipeline` `main`: block force push and deletion (added 2026-11-07: Batch 3 drill 8 showed whoever pushes there controls CI). Direct pushes stay allowed.
- [x] GitHub tag ruleset on `v*`: block update and deletion. Creation stays allowed: the token acts as you, so GitHub cannot tell a Jenkins tag from a hand-made one (changed 2026-11-07: HTTPS token instead of a deploy key, at your request).
- [x] Merge the Batch 1 role to `main` with `VERSION` = `0.1.0`.

**Done when**

- The `main` build is green and tag `v0.1.0` appears on GitHub.
- Re-running the same `main` build skips the release without failing; the tag is not moved.
- A pull request with `VERSION` set to `v1` goes red at the Version stage and cannot be merged.
- A `main` build that fails any gate creates no tag.
- A red pull request cannot be merged, even by you; a direct push to `main` is refused.
- Moving or deleting `v0.1.0` is refused.
- A small playbook installs the role from `v0.1.0` through `requirements.yml`: the release is usable.

## Batch 4b — PR test on a lab VM

**Goal:** a pull request is merged only after its role also passed on a real RHEL 9 VM. The `ubi9-init` container cannot test what a real host has: firewalld, SELinux enforcing, a real boot and systemd. Added 2026-11-07 at your request.

**What runs when (agreed 2026-11-09; the scope of the CI):**

| Event | Runs | Why |
| --- | --- | --- |
| Push to a branch with no PR | Gates + container test | Fast check, about 1 minute |
| PR opened or updated | Gates + **VM test** (no container) | The real test before a merge |
| Merge to `main` | **Release only** | The PR already tested this exact code; the build only makes the tag |

Gates = Secrets, Version, YAML lint, Ansible lint, Security. A branch with an open PR builds as the PR only. `main` must still build: nothing else can create the tag.

Release tags only a PR merge commit (two parents), so a new repo's first commit is not tagged untested. The role's `main` ruleset allows merge commits only (squash has one parent and would never release). `main` now relies fully on the ruleset: no bypass, ever.

**How it works:**

- **Roles bring only role code (changed 2026-11-09, at your request).** Molecule moved from the role to `ansible-pipeline/ci/molecule/` (`default` for containers, `vm` for the VM). A build stage copies it over anything the role has and fills in the role name from `meta/main.yml`.
- **No verify for now (changed 2026-11-09, at your request).** Molecule proves the role runs and is idempotent; checking what it does belongs to a separate audit on the host. So a role that runs clean but does the wrong thing passes, and the Batch 3 drill 6 catch no longer exists.
- A role whose defaults need something containers lack adds an optional `ci-container-vars.yml` in its root (`webserver_manage_firewall: false`). It is used in the container test only; the VM runs the role's real defaults, so the firewall is on.
- The scenario's create and destroy steps start and remove **one throwaway VM** from the golden image on this workstation's KVM (Terraform with the libvirt provider, run as `jenkins` on the Fedora host through local `qemu:///system`; no agent VM). This is the VM code CD reuses in Batch 6.
- The VM scenario fails if SELinux is not enforcing.
- Runs on pull requests only (changed 2026-11-09 from PRs and `main`).
- The VM is destroyed at the end of every build, also after a failure or an abort (`post { always }`).

**Settle first**

- Golden image: rebuild `rhel9-golden.qcow2` into pool `ci` (found missing 2026-11-09). Packages: each VM registers with Red Hat through cloud-init (`rhsm-org`, `rhsm-activation-key`).
- SSH: one key per run, made by Molecule. Merge check: the VM test is a stage of the PR build, so the existing `pr-head` check covers it.

**Done when**

- A pull request shows the VM test green, and the merge rule needs it.
- A change that works in the container but breaks on a real host is red only in the VM test. (Not run, at your request.)
- No VM is left after a green, a red and an aborted build. (Green proven; red and aborted not run, at your request.)

## Batch 5 — Any role, zero pipeline setup

**Goal:** a new role gets the full CI without touching the pipeline, and the CI is documented well enough to use without help.

**Steps**

- Dropped 2026-11-10: template repo. It would give new roles nginx code to delete; the layout in the onboarding guide does the job.
- Changed 2026-11-10: one multibranch job per role stays. Organization folder is for later: on a personal account the webhook and rules stay per repo, and it would replace the current job and its build history.
- [x] Create a second role, `ansible-role-motd`, from the onboarding guide; role code only.
- [x] Docs in `ansible-pipeline`: `README.md` (what it is, diagram, gates, releases, limits), `docs/ci/onboarding-a-role.md`, `docs/ci/troubleshooting.md` (written 2026-11-07, before the second role; changed: the gate table lives in the README instead of a separate `docs/ci/gates.md`).
- [x] Follow `docs/ci/onboarding-a-role.md` for the second role and fix what it gets wrong.

**Done when**

- The second role's repo is built and green without any change in Jenkins or `ansible-pipeline` (or with only the documented job setup).
- A change to the central `Jenkinsfile` reaches both roles on their next build (changed 2026-11-10: proven by the next real pipeline change, no edit made only for a test).
- Following only `docs/ci/onboarding-a-role.md`, a new role reaches a green build.

**CI is done here.** Its output for CD: role tags `vX.Y.Z` that passed every gate.

## Batch 5b — Container test like the VM

**Why (2026-11-11):** `ansible-role-jenkins` failed the container test at `loginctl enable-linger`, a task that works on a VM. The `branch-gates-only` idea (no container test) was dropped for ansible-lockdown's approach: make the container close to the real host before the role runs.

**Steps**

- [x] Container: `privileged: true` (Podman's systemd mode already mounts what lockdown adds by hand for Docker).
- [x] `prepare`: register with Red Hat (UBI has no firewalld), install what a RHEL minimal install has, start firewalld and logind (`ubi-init` masks it). `cleanup`: unregister.
- [x] VM: registers in the same `shared/register.yml` instead of cloud-init, so the key is no longer in Terraform state or the cloud-init disk.
- [x] Layout: `ci/molecule/shared/` (`site.yml`, register, unregister), `container/`, `vm/`.
- [x] Role `ci/` folder, all optional: `site.yml` (its play, `hosts: all` checked), `group_vars/all.yml`, `container.yml`, `vm.yml`. Root `ci-container-vars.yml` still read until webserver moves it.
- Changed 2026-11-14, at your request: the container is Rocky Linux 9 (lockdown's image), not UBI. Its public repos have every RHEL 9 package, so the container no longer registers: `prepare` installs `@core` (the golden image's minimal install, minus firmware), starts firewalld and logind. Register and unregister moved to `vm/`; the Molecule stage has no credentials.
- Changed 2026-11-13, at your request: the PR test drops Molecule for lockdown's way: Terraform makes the VM, `ansible-playbook` runs the role's play (`ci/site.yml` or ours) twice, the second must report `changed=0` (`ci/molecule/vm/vm-test.sh`). Unregister and `terraform destroy` run in the script and in Jenkins `post`. The container test keeps Molecule.

**Done when**

- `ansible-role-jenkins` and `ansible-role-registry` pass the container test with nothing added to the role: passed (jenkins `staging` #5, registry `staging` #2).
- A PR passes the VM test with `vm-test.sh` (plain `ansible-playbook`): not yet run.
- `ansible-role-k3s` (`ci/group_vars` for the lab registry, no Argo CD in the container): closed at your request on 2026-11-14 to start CD; not run in Jenkins.


## Batches 6–10 — moved

CD is planned in `~/ansible-deploy/PLAN.md` (changed 2026-11-14: production-style installs replace the staging → production webserver lab that was here).

## Batch 11 — Wrap-up

**Goal:** the CI is documented well enough that someone else can repeat it.

**Steps**

- [x] README, onboarding, setup guide, evidence, troubleshooting (`docs/ci/`, pictures in `docs/images/`).
- [ ] Lessons learned: what broke, what was slow, what surprised you.

**Next phase, in suggested order**

1. Builds on a separate agent instead of the built-in node; webhooks straight to a reachable Jenkins URL instead of the smee relay.
2. Secrets from a vault (HashiCorp Vault or Ansible Vault) instead of Jenkins credentials.
3. A multi-node VM test, for roles such as k3s with agents.

## Repo layout (reference)

Local folders sit side by side in `/home/bunny/`; each is its own GitHub repo, created in the batch shown.

```text
ansible-pipeline/                    # Batch 0 — the CI itself (this folder)
├── Jenkinsfile                      # central role CI: gates + release
├── ci/molecule/                     # container/, vm/, shared/: the tests, copied into each build
├── ci/requirements-*.txt            # pinned tool versions for /opt/ci and /opt/checkov
├── docs/PLAN.md                     # this plan
├── docs/ci/                         # setup guide, onboarding, evidence, troubleshooting
└── docs/images/                     # pictures for the README and docs

ansible-role-<name>/                 # one per role; no pipeline code
├── defaults/  tasks/  handlers/  templates/
├── meta/main.yml                    # also the marker file that makes a branch buildable
└── ci/                              # optional: site.yml, group_vars/{all,container,vm}.yml
```

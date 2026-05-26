# Lab: Default Directory ACLs — `setfacl -d` and inheritance you can predict

- **Series:** linux-ops-mastery — RHCSA Permissions, Special Bits & ACLs
- **Subjects covered:** Difference between **access ACL** and **default ACL**, `setfacl -d -m` syntax, how defaults clone onto new files vs existing files, pairing defaults with `umask`, verifying with `getfacl` vs `getfacl -d`, inheritance limits you must still teach (execute bit on dirs, cross-filesystem moves)
- **Career arcs covered:** RHCSA (shared project dropboxes), RHCE (template directories in playbooks), SRE (incident handover folders), DevOps (artifact retention roots), AI/MLOps (per-run result directories with uniform ACL templates)
- **Prerequisite:** Labs 47–49
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 mkdir baseline · 2–3 first default rows · 4–5 verify child files vs subdirs · 6 capstone project skeleton + cleanup

---

## Objective

A **default ACL** lives on a **directory inode** and tells the kernel which ACL rows to **copy** onto newly created child objects. It does not time-travel backward onto old files. By the end of this lab you can set a directory so every **new** file inside inherits predictable named-user or mask behavior — the pattern engineering teams use for `/data/projects/new-repo/` skeletons.

The capstone is a miniature "project template" directory: defaults + proof file + proof subdirectory, verified, then removed.

> **Lab safety note:** Entire tree under `/root/default-acl-lab`. Requires ACL-capable mount (Lab 47).

---

## Concept: Access ACL Answers "Now"; Default ACL Answers "Next Child"

```
   DIRECTORY /incoming   carries TWO parallel concepts:

   ACCESS ACL   — who may cd / ls / create here today
   DEFAULT ACL  — blueprint rows stamped onto new children

   New file F:
      inherits default rows converted to access rows
      still intersects umask bits for base mode
```

Defaults never replace understanding `umask`. They **add** ACL rows after creation semantics run.

> **Why this matters:** Without defaults, every `touch` in a shared tree needs a follow-up `setfacl` — which humans forget. Defaults are how you scale politeness.

---

## 📜 Why Default ACLs Exist — The Story

Shared project volumes predated configuration management. Administrators needed **one mkdir** to define policy for thousands of future files created by unpredictable humans and daemons. Default ACLs became the kernel-enforced template: set once on the directory, inherit on create.

Modern shops still use them where Ansible/Salt do not own the tree end-to-end — especially NFS home directories, legacy build roots, and cross-team SFTP landing zones.

> **The point of the story:** Defaults are not "ACLs for lazy people." They are **consistency machines**.

---

## 👪 The Default ACL Family — Who Lives There

### Commands

| Op | Example |
|---|---|
| Set default rows | `setfacl -d -m u:alice:rwx dir` |
| Read defaults only | `getfacl -d dir` |
| Wipe defaults | `setfacl -k dir` (careful — Lab 53 area) |

### Interaction partners

| Partner | Role |
|---|---|
| `umask` | Strips base permission bits at create |
| `cp -p` | May preserve ACLs — know the flags |
| `mv` across devices | Recreates — ACL behavior changes |

> **The point of the family tree:** Defaults + umask + occasional `chmod` on template dir = complete story.

---

## 🔬 The Anatomy of `setfacl -d -m g:devs:r-x DIR` — In One Diagram

```
$ setfacl -d -m g:devs:r-x /data/incoming
 │    │   │  │        │   └── directory inode only
 │    │   │  └─ default row for future children
 │    │   └─ modify merge
 │    └─ default ACL namespace
 └─ setfacl utility

Result stored as *default* rows on directory:
  default:group:devs:r-x
```

> **Reading rule:** `-d` always pairs with **directory** targets — applying defaults to files is invalid.

---

## 📚 Default ACL Reference Table

| Task | Command |
|---|---|
| Default user rw | `setfacl -d -m u:alice:rw- d` |
| Default mask | `setfacl -d -m m::rwx d` |
| Show | `getfacl -d d` |
| Remove all defaults | `setfacl -k d` |

> **Rule one of defaults:** Verify on a **fresh** `touch`, not on yesterday's files.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "New files inherit …" phrasing maps to defaults. |
| **RHCE candidate** | Ansible `default` parameter on `posix_acl`. |
| **SRE / Platform** | SFTP inbound directories. |
| **DevOps** | Jenkins workspace roots on shared NFS. |
| **AI / MLOps** | Run-scoped output dirs with uniform readability. |

---

## 🔧 The 6 Tasks

---

### Task 1 — Directory baseline and group

**Purpose:** Create `devs` group for named default rows.

```bash
sudo -i
mkdir -p /root/default-acl-lab/project
getent group devs >/dev/null || groupadd devs
chmod 770 /root/default-acl-lab/project
chgrp devs /root/default-acl-lab/project
ls -ld /root/default-acl-lab/project
```

**Human-Readable Breakdown:** Tight directory — only root + devs traverse for now.

**Expected output:**

```text
drwxrwx--- 2 root devs 6 May 26 10:20 /root/default-acl-lab/project
```

**Switches**

| Token | Meaning |
|---|---|
| `chmod 770` | owner rwx, group rwx, other none |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| cannot chgrp | `groupadd devs` first |

---

### Task 2 — Add default ACL rows (user + mask)

**Purpose:** Stamp template for future children.

```bash
setfacl -m g:devs:rwx /root/default-acl-lab/project
setfacl -d -m u:alice:rwx /root/default-acl-lab/project
setfacl -d -m m::rwx /root/default-acl-lab/project
getfacl /root/default-acl-lab/project
```

**Human-Readable Breakdown:** First line is **access** ACL for group devs on dir. Next lines are **defaults** for alice + mask on new objects.

**Expected output:**

```text
# file: /root/default-acl-lab/project
# owner: root
# group: devs
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:alice:rwx
default:group::rwx
default:mask::rwx
default:other::---
```

**Switches**

| Token | Meaning |
|---|---|
| `-d -m` | Modify **default** ACL |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Operation not supported | Lab 47 |

---

### Task 3 — Create new file and directory, compare inherited rows

**Purpose:** See defaults become access rows on children.

```bash
touch /root/default-acl-lab/project/newfile.txt
mkdir /root/default-acl-lab/project/sub
getfacl /root/default-acl-lab/project/newfile.txt
getfacl /root/default-acl-lab/project/sub
```

**Human-Readable Breakdown:** `newfile.txt` should show named rows copied from defaults (exact intersection with umask may adjust base bits — observe).

**Expected output:**

```text
# file: .../newfile.txt
user::rw-
user:alice:rwx
group::rwx
mask::rwx
other::---
```

**Switches**

| Token | Meaning |
|---|---|
| `touch` | Creates plain file |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Missing alice row | Defaults not set — repeat Task 2 |

---

### Task 4 — Tune `umask` once to see interaction

**Purpose:** Prove umask still strips base mode bits.

```bash
(oldmask=$(umask); umask 077; touch /root/default-acl-lab/project/secret.u77; umask "$oldmask")
getfacl /root/default-acl-lab/project/secret.u77
ls -l /root/default-acl-lab/project/secret.u77
```

**Human-Readable Breakdown:** Subshell-style one-liner saves/restores umask; file should be maximally private on **owner base triple** while ACL rows may still exist.

**The story:** Candidates forget umask; seniors set defaults **and** document expected umask in README.

**Expected output:**

```text
-rw-------+ 1 root devs 0 ... secret.u77
```

**Switches**

| Token | Meaning |
|---|---|
| `umask 077` | Owner-only base mode for new files |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Syntax error | Split into multiple lines without subshell trick |

---

### Task 5 — Default **other** tighten

**Purpose:** Ensure new children keep `other::---` via default row.

```bash
setfacl -d -m o::--- /root/default-acl-lab/project
touch /root/default-acl-lab/project/other-tight.txt
getfacl /root/default-acl-lab/project/other-tight.txt
```

**Human-Readable Breakdown:** Adds `default:other::---` so world does not gain surprise bits on create.

**Expected output:**

```text
default:other::---
...
other::---
```

**Switches**

| Token | Meaning |
|---|---|
| `-d -m o::---` | Default other triple |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| world still shows `r` | Base policy + umask interplay — re-read full stanza |

---

### Task 6 — Capstone: nested tree proof + cleanup

**Purpose:** Create nested dir, verify it received default ACL itself (directory inheritance chain).

```bash
mkdir -p /root/default-acl-lab/project/a/b
getfacl /root/default-acl-lab/project/a/b | head -n 15
```

**Cleanup**

```bash
setfacl -k /root/default-acl-lab/project 2>/dev/null || true
setfacl -b /root/default-acl-lab/project 2>/dev/null || true
rm -rf /root/default-acl-lab
groupdel devs 2>/dev/null || true
exit
```

**Human-Readable Breakdown:** Strip defaults (`-k`) before brute `-b` if you like clean rooms — order varies by need.

**Expected output:**

```text
# file: .../project/a/b
...
default:user:alice:rwx
...
```

**Switches**

| Token | Meaning |
|---|---|
| `setfacl -k` | Remove default ACL only |
| `setfacl -b` | Remove all extended ACL entries |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| busy | `cd /root` |

---

## 🔍 Default ACL Decision Guide

```
Need inheritance?
  │
  ├── Same rights for all new children in subtree
  │     └── setfacl -d -m ... on parent directory
  │
  ├── One-off file
  │     └── normal setfacl on file (no defaults needed)
  │
  ├── Fix legacy mess
  │     └── find + setfacl (outside scope) or Ansible loop
  │
  └── Cross-filesystem mv broke ACLs
        └── reapply defaults + walk children
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Create project dir, `devs`, chmod/chgrp
- [ ] 02 Access + default rows via `setfacl -d`
- [ ] 03 touch + mkdir, `getfacl` children
- [ ] 04 umask 077 experiment
- [ ] 05 `default:other::---`
- [ ] 06 Nested proof, strip ACLs, delete tree

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Using `-d` on files | Invalid argument | Directories only |
| Expecting defaults on existing files | unchanged | touch new or recurse apply |
| Ignoring umask | surprising base bits | Document umask |
| `cp` without `-p` | ACLs vanish | Use `-a` or `-p` |
| `mv` across FS | ACLs change | re-verify `getfacl` |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Be able to say: "Defaults apply on **create**, not retroactively."

**RHCE candidate**
- Use `default: yes` (or module-specific keys) explicitly.

**SRE / Platform interview**
- Mention umask interaction unprompted — instant credibility.

**DevOps**
- Encode umask in systemd `UMask=` for daemons creating under default ACL dirs.

**AI / MLOps**
- Training job wrappers `mkdir run_id && verify getfacl`.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 48 — Viewing ACLs | `getfacl -d` |
| Lab 52 — ACL Masks | default mask rows |
| Lab 53 — Removing ACLs | `-k` vs `-b` |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)

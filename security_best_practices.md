# Security Best Practices: Permissions & Safe Data Storage
 
*Supplement to the AuraCore WSL & Linux Onboarding Guide*
 
Linux is a multi-user system, so it controls who can see and change every file. This guide shows you how to read those controls and where to keep your sensitive data safe. Everything here is done in the **command line interface**.
 
---
 
## 1. Understanding Directory and File Permissions
 
Every file and directory has permissions that decide who can do what with it. There are three basic rights:
 
| Right | Letter | On a file | On a directory |
|-------|--------|-----------|----------------|
| Read | `r` | View the contents | List what is inside |
| Write | `w` | Modify the contents | Add or delete items inside |
| Execute | `x` | Run it as a program | Enter it (`cd` into it) |
 
### Viewing permissions with `ls -l`
 
The `-l` option gives the **long listing format**, which shows permissions:
 
```bash
ls -l
```
 
Example output:
 
```text
-rw-r--r-- 1 aya aya  220 Jan 10 09:12 notes.txt
drwxr-xr-x 2 aya aya 4096 Jan 10 09:15 projects
-rwx------ 1 aya aya  512 Jan 10 09:20 backup.sh
```
 
### How to read the first column
 
Take `-rw-r--r--` as an example. It has 10 characters:
 
```text
-   rw-   r--   r--
|    |     |     |
|    |     |     +-- Others (everyone else)
|    |     +-------- Group
|    +-------------- Owner (user)
+------------------- Type: "-" = file, "d" = directory
```
 
- The **first character** is the type. `-` means a regular file and `d` means a directory.
- The next three characters are the **owner's** rights, then the **group's**, then **everyone else's**.
- A dash (`-`) in a slot means that right is **not** granted.
 
Applying that to the sample output:
 
- `notes.txt` (`-rw-r--r--`): the owner can read and write, while the group and others can only read.
- `projects` (`drwxr-xr-x`): a directory. The owner has full rights, and others can list and enter it but not change it.
- `backup.sh` (`-rwx------`): only the owner can read, write, and run it. This is private.
 
> 💡 You can combine options: `ls -la` shows permissions **and** hidden files at the same time.
 
---
 
## 2. Security Guideline: Keep Sensitive Data in Your `/home` Directory
 
> **Rule:** Store all sensitive data (credentials, API keys, device configurations, personal documents) inside your own `/home` directory, never in the root directory.
 
### A quick note on the word "root"
 
In Linux, the word *root* is used in two ways:
 
- The **root directory** is the very top of the file system, written as a single **slash**: `/`. Everything else sits beneath it.
- The **root user** is the all-powerful administrator account.
 
You can see the top level with:
 
```bash
ls /
```
 
Your personal space is `/home/yourname`, which you can reach from anywhere with:
 
```bash
cd ~
```
 
### Why `/home` and not the root directory?
 
- **Privacy by default.** Your home directory is *yours*. Other users on the system generally cannot read your files there, while locations directly under the root directory are shared system areas with looser or different access rules.
- **Isolation limits damage.** Keeping your data in `/home` separates it from system files. A mistake or a compromised program running as you cannot easily reach beyond your own space.
- **System areas are protected for a reason.** Folders directly under `/` (such as `/etc`, `/bin`, `/var`) hold operating system files and services. Changing them requires administrator rights, and doing so carelessly can break the system.
- **Placing files at the top level encourages unsafe permissions.** Files created directly under `/` need elevated privileges (`sudo`), which tempts people to loosen permissions so they can "just get it working." That exposes data to others.
- **Backups and cleanup are predictable.** Our team can back up and manage `/home` consistently, while stray files in system directories may be overwritten during updates.
 
### What counts as sensitive data?
 
If losing it or leaking it would cause problems, treat it as sensitive. Examples:
 
- **Passwords and tokens**, including API keys and SSH keys
- **Device configuration files**, such as IoT device credentials and network settings
- **Personal or customer documents**
- **Project files** that are not meant to be public
 
### Do and don't
 
| ✅ Do | ❌ Don't |
|------|---------|
| Save work in `/home/yourname/projects` | Save credentials or notes in `/` or `/tmp` |
| Check permissions with `ls -l` | Make files open to everyone just to avoid errors |
| Use `sudo` only when you truly must | Work as the root user for everyday tasks |
 
### Safety checklist
 
- [ ] My sensitive files live under `/home/yourname`.
- [ ] I checked them with `ls -l` and nothing is open to "others" that shouldn't be.
- [ ] I am not storing secrets in the root directory.
- [ ] My private files use restrictive permissions, such as `chmod 600`.
- [ ] I only use `sudo` when I understand why.
 
---
 
## 3. Changing Permissions with `chmod`
 
Once you can read permissions with `ls -l`, you can also change them with `chmod` ("change mode"). This is how you make a private file truly private.
 
### The number system
 
Each right has a number value, and you add them together for each of the three groups (owner, group, others):
 
| Right | Value |
|-------|-------|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
 
For example, `rw-` is 4 + 2 = **6**, and `r--` is just **4**. A three-digit number then sets owner, group, and others in that order.
 
| Number | Meaning | Typical use |
|--------|---------|-------------|
| `600` | Owner: read and write. Group and others: nothing | Private files such as keys and notes |
| `644` | Owner: read and write. Group and others: read only | Normal files that are fine to share |
| `700` | Owner: full access. Everyone else: nothing | Private scripts and folders |
 
### Example
 
```bash
# Check the current permissions
ls -l secrets.txt
# -rw-r--r-- 1 aya aya 42 Jan 10 09:30 secrets.txt   (others can read it!)
 
# Make it private to you only
chmod 600 secrets.txt
 
# Confirm the change
ls -l secrets.txt
# -rw------- 1 aya aya 42 Jan 10 09:30 secrets.txt
```
 
Now only the owner can read or write `secrets.txt`.
 
> 💡 **Tip:** Run `man chmod` for the full manual, or `chmod --help` for a quick reminder.
 
---
 
## 4. Be Careful with `sudo`
 
`sudo` lets you run a single command with administrator (root user) power. It is useful, but it can also change or delete critical system files without warning.
 
- Use `sudo` only when you understand **why** a command needs it.
- Never paste a command containing `sudo` from the internet without knowing what it does.
- If a command works only with `sudo` and you are just trying to save your own file, you are probably in the wrong place. Go back to your `/home` directory instead.
 
---
 
## Remember
 
Because Linux is **open source**, its security model is publicly documented and heavily reviewed. That still doesn't protect you from careless habits. Good habits do: check permissions with `ls -l`, and keep sensitive data in your own `/home` directory.
 
Stuck? Try `ls --help` for a quick reminder or `man ls` for the full manual, and ask your instructor anytime.
 

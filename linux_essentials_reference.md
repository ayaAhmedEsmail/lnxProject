

 
# Welcome to AuraCore Boot Camp
 
**To:** AuraCore Boot Camp Trainee Cohort.\
**From:** Elena Rostova, Senior Infrastructure Architect.\
**Subject:** Welcome to AuraCore Boot Camp: Your WSL & Linux Starter Guide.

Hi everyone,
 
Welcome to AuraCore Technologies! We are thrilled to have you join our AI & Machine Learning Boot Camp. 
As you prepare to work with our edge computing infrastructure and IoT devices, we first need to build a rock-solid technical foundation.
 
Because AuraCore's secure operating systems are deeply rooted in the **open source** community, much of our server infrastructure is built on Linux.
To standardise your training environment on your company-issued laptops, we use the Windows Subsystem for Linux (WSL). 
This guide will help you move confidently from a graphical user interface to a powerful text-based environment. 
It may feel unfamiliar at first, but every engineer here started exactly where you are now. 
 
---
 
## 1. Setting Up Your Command Line Interface (WSL)
 
To get started, you need to enable Linux on your Windows machine. Follow this 3-step configuration checklist to enable and open WSL:
 
1. **Open PowerShell as Administrator:** Click the Windows Start menu, type `PowerShell`, right-click **Windows PowerShell**, and select **Run as administrator**.
2. **Install WSL:** In the PowerShell window, type the following command and press Enter:
 
   ```powershell
   wsl --install
   ```
 
   *(This command enables the required Windows features and installs the default Linux distribution, Ubuntu.)*
3. **Launch the Interface:** Restart your laptop to apply the changes. Once you are logged back in, open the Start menu and search for **Ubuntu** (or type `wsl` in a terminal window) to launch your new **command line interface**. On first launch, you will be asked to create a Linux username and password.
 
**Success check:** You should see a prompt like `yourname@laptop:~$`.
 
>  **Tip:** When you type your password in Linux, nothing appears on screen. That is normal. Keep typing and press Enter.
 
---
 
## 2. Navigating the File System
 In Windows, your files live on drives like `C:\`. Linux works differently. Everything sits in one big tree that starts at a single point called the **root** directory, written as a single forward **slash** (`/`).

Two things to know:

- **Root (`/`)** is the very top of the tree. Everything on the system lives under it. Unless you're an administrator, you shouldn't change anything here.
- **Home (`~`)** is your personal workspace, usually at `/home/your_username`. This is where your boot camp projects, datasets and scripts belong. Whenever you open WSL, you start here.

One small difference from Windows: Linux separates folders with a forward slash (`/`), while Windows uses a backslash (`\`).

Two commands will help you find your way around:

```bash
pwd          # shows which folder you're in right now
cd ~         # takes you back to your home directory from anywhere
```

---
Once your terminal is open, you will rely on text commands rather than clicking on folder icons to look around.

- **Listing directories:** To see the files and folders in your current location, use the `ls` command.
- **Paths and structure:** Linux uses a forward **slash** (`/`) to separate directories, the opposite of the backslashes used in Windows.
-  The very top of the Linux file system is called the **root** directory as we mention before, written as a single `/`.
- **Finding hidden files:** Many vital configuration files are hidden by default. Their names start with a period, such as `.bashrc`. To reveal them, use the `ls -a` syntax. The `-a` option means "all", so no hidden file is missed.
 
```bash
# Standard list of visible files and directories
ls
 
# List all files, including hidden configuration files
ls -a
```
 
Example output of `ls -a`:
 
```text
.  ..  .bash_history  .bashrc  .profile  Documents  projects
```
 
- `.` is the current directory and `..` is its parent directory.
- `.bashrc` and `.profile` are hidden configuration files.
 
---
 
## 3. Getting Help: `man` vs `--help`
 
The terminal can feel intimidating, but you are never truly stuck. Linux has excellent built-in documentation, and you have two ways to use it:
 
- **Quick refresher (`--help`):** If you already know a command and just need a reminder of its options, add `--help`. It is used for **quick syntax checks** and prints a concise summary straight to your screen.
- **Comprehensive guide (`man`):** If you need a deep explanation, use `man` (short for *manual*). It is used for **detailed manuals** and opens a reading view describing every available option. Press **Space** to scroll, **/** to search, and **q** to quit and return to your prompt.
 ### `--help` vs `man` side by side
 
| | `--help` | `man` |
|---|----------|-------|
| **Purpose** | Quick syntax checks | Detailed manuals |
| **Length** | Short summary | Full documentation |
| **How it behaves** | Prints and returns to prompt | Opens a scrollable reader (press `q` to exit) |
| **Best for** | "What was that option again?" | "How does this really work?" |
| **Example** | `ls --help` | `man ls` |
 
### Which one should I use?
 
1. **Start with `--help`** when you remember the command but forgot a flag.
2. **Switch to `man`** when `--help` is not enough, or you want to understand what an option really does.
 
A real example: you want to know how to see file sizes in readable form.
 
```bash
ls --help       # spot -h, --human-readable in the list
man ls          # press / then type human-readable to read the full explanation
ls -lh          # try it out
```
 
> 💡 **Tip:** Not sure what a command is called? Search manuals by keyword with `man -k copy`. It lists commands related to "copy".
>
> ⚠️ **Note:** A few built-in shell commands, such as `cd`, may not have their own `man` page. For those, try `help cd`.
 
---

 
## Quick Reference

```bash
wsl            # launch WSL from PowerShell
ls             # list files
ls -a          # list all files, including hidden ones
ls --help      # quick syntax reminder
pwd            # show where you are
cd <folder>    # enter a folder
cd ..          # go up one level
cd ~           # go to your home directory
man ls         # full manual for ls
```

---
 
*Next Steps: Please review the accompanying `security_best_practices.md` document to understand AuraCore's file permission standards and data storage policies. Bring your questions on day one, because there are no silly ones here.*
 
**Helpful links:**
- [Install Linux on Windows with WSL (Microsoft)](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Command line for beginners (Ubuntu)](https://ubuntu.com/tutorials/command-line-for-beginners)

  
Warm regards.

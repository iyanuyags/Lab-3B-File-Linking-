# Lab 3B: File Linking 

## Objective

Acting as a Linux systems administrator for Techie Company, organise the company's department files and use file linking so departments can share files without copying them, on a Red Hat Enterprise Linux (RHEL) 10 server. By the end of the lab I should understand:

- How Linux links files and directories
- How inodes work
- Why hard links cannot normally be created for directories
- What happens when original files or links are deleted

## Skills Learned

- Building a directory structure and seeding files with `mkdir`, `echo` and redirection
- Creating hard links with `ln` and soft (symbolic) links with `ln -s`
- Reading inode numbers and link counts with `ls -li`
- Editing a shared file through a link and confirming the change at the original
- Predicting what survives when an original file or a link target is deleted

## Environment

- **OS:** Red Hat Enterprise Linux 10 virtual machine
- **Shell:** Bash, run from GNOME Terminal as a standard user
- **Working directory:** `~/Techie`

## Key Concepts

| Concept | Hard link | Soft (symbolic) link |
|---|---|---|
| What it points to | The same inode (the file's data and metadata) | A path to another file |
| Inode number | Same as the original | Its own, different inode |
| File type in `ls -l` | Regular file (`-`) | Link (`l`), shown as `name -> target` |
| If the original is deleted | Data is still there, link count drops by 1 | Link breaks (dangling link) |
| Works on directories | No | Yes |
| Command | `ln target linkname` | `ln -s target linkname` |

---

## Steps

### Exercise 1: Main Directory Structure Setup

| Task | Command | What it does |
|---|---|---|
| 1. Create the main company directory | `mkdir Techie` then `cd Techie` | Creates `Techie` in the home directory and moves into it |
| 2. Create the four department directories | `mkdir Finance HR IT Management` | Creates all four subdirectories at once |
| 3. Create the sample files | `echo 'Company Budget: $50,000' > Finance/budget`<br>`echo 'Employee Records' > HR/employees`<br>`echo 'Server Configuration' > IT/servers`<br>`echo 'Company Policies' > Management/policy` | `>` writes each line into a new file |
| 4. Display the structure | `tree` | Prints the directory tree |

`tree` shows the four departments, each with its file: **5 directories, 4 files**.

![Directory structure with tree](screenshots/01-directory-structure-tree.png)

### Exercise 2: Hard Linking

Management needs direct access to Finance's budget file, and both departments want to work with the same underlying data.

| Task | Command | What it does |
|---|---|---|
| 5. Hard link the budget file into Management | `ln Finance/budget Management/budget` | Adds a second name that points at the same inode |
| 6. Check the inode numbers | `ls -li Finance/budget Management/budget` | `-i` prints the inode number in the first column |
| 7. Make a change from Management | `cd Management`<br>`echo "Approved by Management" >> budget` | `>>` appends a line to the file |
| 8. Read the budget from Finance | `cd ../Finance`<br>`cat budget` | Shows whether the change appears there |
| 9. Delete the budget file from Finance | `rm budget` | Removes the Finance name for the file |
| 10. Read the budget from Management | `cd ../Management`<br>`cat budget`<br>`ls -li budget` | Checks the content and the link count |

Both names share inode **10422**, and the link count (third column) is **2**, so they are one file with two names:

![Hard link with the same inode](screenshots/02-hard-link-same-inode.png)

The line appended from Management appears straight away when Finance reads its copy, because there is only one set of data:

![Change through Management seen in Finance](screenshots/03-hard-link-change-seen-in-finance.png)

After `rm budget` in Finance, Management's budget still reads `Company Budget: $50,000` and `Approved by Management`. It keeps inode **10422**, and the link count drops from **2** to **1**. Deleting a hard link only removes one name; the data stays until the last link is gone. The bottom of this screenshot also shows the start of Exercise 3:

![Original deleted, hard link survives, soft link created](screenshots/04-original-deleted-and-soft-link-created.png)

### Exercise 3: Soft Linking

HR wants to open the company policy without navigating into Management every time, through a file called `policy-access`.

| Task | Command | What it does |
|---|---|---|
| 11. Create a soft link in HR | `cd ../HR`<br>`ln -s ~/Techie/Management/policy policy-access` | Creates a symbolic link that stores the path to the policy |
| 12. Verify the link | `ls -li policy-access ~/Techie/Management/policy` | Shows both files with their inodes and types |
| 13. Read the policy through the link | `cat policy-access` | Follows the link to the original file |
| 14. Modify the file through the link | `echo "No Unauthorized Access" >> policy-access` | Appends to the original through the link |
| 15. Read the original in Management | `cd ../Management`<br>`cat policy` | Confirms the change reached the original |

In screenshot 04, `ls -li` shows the difference from a hard link: the original policy is inode **50336810**, while `policy-access` has its own inode **16781657**, starts with `l` (`lrwxrwxrwx`) and points `-> /home/yagi/Techie/Management/policy`.

Reading `policy-access` returns `Company Policies`. After appending through the link, `cat policy` in Management shows `Company Policies` and `No Unauthorized Access`:

![Reading and modifying through the soft link](screenshots/05-soft-link-read-and-modify.png)

### Extra: Directory Hard Links and Dangling Soft Links

To prove the last two objectives, I tested two more cases from `~/Techie`.

| Task | Command | What it does |
|---|---|---|
| Try to hard link a directory | `ln HR HR-link` | Fails, because hard links to directories are not allowed |
| Soft link a file, then delete the target | `ln -s ~/Techie/IT/servers servers-link`<br>`rm IT/servers`<br>`cat servers-link` | Shows what happens to a soft link when its target is removed |

`ln` refuses with **`hard link not allowed for directory`**. Hard-linked directories could create loops in the file system tree and give a directory more than one parent, which would break tools like `find` and `du` that walk the tree.

After `IT/servers` is deleted, `cat servers-link` returns **`No such file or directory`**. The soft link still exists but points at a path that no longer does, so it is a dangling link. This is the opposite of the hard link in Exercise 2, which kept the data alive.

![Directory hard link refused and dangling soft link](screenshots/06-directory-hard-link-and-dangling-soft-link.png)

---

## Objectives Achieved

By the end of this lab, I could create hard and soft links, prove that a hard link shares the same inode as the original and survives the original being deleted, show that a soft link breaks when its target is removed, and explain why directories can't be hard linked.

| Objective | Shown by | Proof |
|---|---|---|
| How Linux links files and directories | `ln`, `ln -s`, `ls -li` | Hard link `Management/budget` and soft link `HR/policy-access` created, and a change made through each link appeared in the original (screenshots 02 to 05) |
| How inodes work | `ls -li` | Both budget names share inode 10422 with a link count of 2, while the soft link has its own inode 16781657, separate from the policy's inode 50336810, because it only stores a path (screenshots 02 and 04) |
| Why hard links cannot normally be created for directories | `ln HR HR-link` | `hard link not allowed for directory` (screenshot 06) |
| What happens when original files or links are deleted | `rm`, `cat`, `ls -li` | Deleting `Finance/budget` left Management's copy intact with link count 1 (screenshot 04), while deleting `IT/servers` left `servers-link` dangling (screenshot 06) |

**Result:** Techie Company's department files were organised under `~/Techie`, with Finance and Management sharing one budget file through a hard link and HR reaching the company policy through a soft link, on RHEL 10.



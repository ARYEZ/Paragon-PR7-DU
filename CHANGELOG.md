# Changelog

## 0.3.4

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.3.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.3.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.3.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.3.0

- **Open in PR7-E**: when PR7-E is installed, the right-click menu opens a folder (or a file's folder) in it, whether or not PR7-E is Windows' folder app.

## 0.2.0

- **One finish for the whole family.** Choosing OBSIDIAN or AURORA here switches every Paragon app, open ones included (within a couple of seconds), and every app starts in the family's choice.
- In AURORA, group titles and selected rows are dark and readable (they were white on the light finish).

## 0.1.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 0.1.0

- First release: shows what fills a disk, the way WizTree does. With administrator rights it reads an NTFS drive's
  own index (the Master File Table) in one go; otherwise it walks the folders. It has a tree of folders with "% of
  parent" bars, the biggest files on the drive, file types, and a treemap where each file is a block coloured by its
  kind and linked to the lists. Right-click to open a file, show it in its folder (PR7-E when it's your folder app),
  copy its path or delete it to the Recycle Bin (totals update without a rescan). OBSIDIAN and AURORA finishes; it
  updates itself like the other family apps.

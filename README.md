# windows-restore-point
{ point to rembember ✅ Another physical disk is better (external HDD/SSD, USB, network drive, cloud)
⚠️ Same disk but different partition is not fully safe

Example:

Good:

Disk 1 (C:) Windows
Disk 2 (D:) Backup

Less safe:

Disk 1
 ├─ C: Windows
 └─ D: Backup

If the whole disk fails, both C and D can be lost.

For System Restore Point:

It uses the same Windows drive (usually C:)
You don't need another disk
It is only for system recovery, not file backup.}


Method 1: Open File Explorer from Windows Setup
Boot from Windows USB.
On the first setup screen (Language selection), press:

Shift + F10 (opens CMD)

Type:
explorer.exe
Press Enter

Windows File Explorer will open (GUI).

Method 2: Use Open Dialog (without Explorer)
Press Shift + F10
Type:
notepad
In Notepad:
Click File
Click Open
Change "File type" to All Files
Browse drives and folders graphically

You can copy/paste files from here.

Method 3: From Repair Mode GUI
Boot Windows USB
Click Repair your computer
Go:

Troubleshoot → Advanced options → Command Prompt

Then type:

explorer.exe

Note: During normal Windows installation, File Explorer is not loaded by default, so you need to launch it manually.

windows recovery point requirement and how to do this and what data i can recover and what i loose during windows recovery
What is Windows Recovery Point (System Restore Point)?

A System Restore Point is a saved snapshot of important Windows system files and settings. It allows you to roll back Windows to an earlier working state if something goes wrong (bad driver, software install, update issue, registry problem).

It is not a full backup.

Requirements for Windows Recovery Point
1. System Protection must be ON

Check:

Press Win + R
Type:
sysdm.cpl
Go to System Protection tab
Select your Windows drive (usually C:)
Click Configure
Select:

✅ Turn on system protection

Set disk usage (example):

5–10 GB is usually enough
2. Enough free disk space

Need free space on the drive where restore points are stored.

Example:

256 GB SSD → keep 10–20 GB free
500 GB HDD → keep 20–50 GB free
3. Windows services should work

Open:

services.msc

Check:

Volume Shadow Copy → Running
Microsoft Software Shadow Copy Provider → Running
Task Scheduler → Running
How to Create a Restore Point
Method 1 (GUI)
Press Win key
Search:
Create a restore point
Open it
Select C:
Click Create
Give name:

Example:

Before Driver Install
Click Create
Method 2 (PowerShell)

Open PowerShell as Admin:

Checkpoint-Computer -Description "Before Update"
How to Use Recovery Point
From Windows
Press:
Win + R
Type:
rstrui
Next
Select restore point
Click Finish

PC restarts and restores.

If Windows is not starting
Turn PC ON/OFF 3 times to enter Recovery
Go:
Troubleshoot
→ Advanced Options
→ System Restore
Select restore point
What Data Can Be Recovered?

System Restore can recover:

✅ Windows system files
✅ Registry settings
✅ Drivers
✅ Windows updates
✅ Installed programs (sometimes)
✅ System configuration
✅ Services settings

Example:

You install a bad graphics driver → Restore → driver removed.

What Data Will NOT Be Recovered?

System Restore does NOT restore personal deleted files:


but blew these files did not deletet, these all file recovered
* Documents
* Pictures
* Videos
* Desktop files
* Downloads
* Personal folders

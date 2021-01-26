***Summary***

    Windows System restore automatically or manually creates a back-up or snap-shot of your drive, especially but not exclusively the Windows Registry, program executables, supporting files.
    Windows will automatically create a restore point when programs or updates are installed and when drivers are installed (also when System Restore is used, allowing it to be undone, though this does not work in Safe Mode). As such, I shouldn't need to worry about creating manual restore points unless I plan to use it. Old restore points will be removed automatically, presumably when the allotted space is reached.
    Different versions of windows keep System Restore in different paths within the Control Panel, but you can always find it by invoking C:\Windows\System32\rstrui.exe




***Notes***

https://www.lifewire.com/how-to-use-system-restore-in-windows-2626131
In Windows 10/8/81:

Found under the System Protection tab of System Properties
Windows automatically creates system restore points when I "Windows Modules Installer" is used, presumably when I install something.
Having it scan for effected programs, seems like all kinds of auto-updates will trigger this too?

You can undo a system restore, unless it was performed from Safe Mode


In Windows 7/Vista:

Found under System Tools (quite sensible)
Otherwise pretty much the same.


In Windows XP:

Again, under System Tools
Pretty much the same


"Windows System Restore utility will not in any way affect your non-system files like documents, music, video, emails, etc.", so if you want to retrieve lost files try a file recovery program.
Windows should automatically create restore points before any "normal" large changes, so I'll probaboy only need to manually create restore point if going to attempt a real "hold my beer" activity.

Oooh! Rather than sifting through Microsofts various and ever changing structures, system restore can always be summoned by calling rstrui.exe
That's nice to know. I'd rather no one trick than have to remember several. Let's be honest, I was never going to remember where Windows puts this feature and would always just search for it, either within the system or online, but I might actually remember the .exe. Also, this means I could call for a system restore in a script! Or, obviously, if the gui is broken. That's cool.

https://www.lifewire.com/how-to-start-system-restore-from-the-command-prompt-2624522
Interesting note, malicious programs will sometimes masquerade as the rstrui.exe in other parts of the system (the real one will only be found at C:\Windows\System32\rstrui.exe)


https://www.lifewire.com/what-is-a-restore-point-2625988
Ah, here we go. From a linked page:
"A restore point is created automatically before:
- a program is installed, assuming the program's installer tool is compliant with System Restore.
- an update is installed via Windows Update.
- an update to a driver.
- executing a System Restore, which allows for undoing the restore.
Restore points are also created automatically after a predetermined time, which differs depending on the version of Windows you have installed:
- Windows 10/8/7: Every 7 days if no other restore points exist over that time frame.
- Windows Vista: Every day if a restore point was not already created that day.
- Windows XP: Every 24 hours no matter what restore points already exist."


Oh cool, in everything after XP a restore point is actually a "volume shadow copy, a kind of snapshot of your entire drive, including all of your personal files. However, during a System Restore, only non-personal files are restored."
[Source](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)



> The Windows Registry is a database where Windows and many programs store their configuration settings. You can edit the registry yourself to enable hidden features and tweak specific options. These tweaks are often called “registry hacks.”

The Registry is actually several databases, some system-wide and some user-specific.

Windows and other programs store their configuration info in the registry

- Programs can store all, some, or none of their settings here.

Not usually meant to be human accessible, but...

__You can edit the register with the Registry Editor__, which comes with Windows. "It lets you click through the registry and change individual registry settings."

A __registry hack__ is basically just instructions on what setting to change to accomplish a task, and can let you do things that there aren't standard options for in Windows (or on your version of Windows, as in home v. pro)

- _Not dangerous_ __if you know what you're doing__. Classic.
- Back up the registry before you start messing with it.

`regedit.exe` can be called to edit the registry

- From there, follow your recipe

A `.reg` file is a text file, basically a script, that will make a registry change when executed.

Natureally, you can make your own `.reg` hack files, as you might do to save all your preferred settings and tweaks to use on a fresh install (and then save it to your github, obviously).


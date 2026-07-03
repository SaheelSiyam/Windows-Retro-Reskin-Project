# Windows-Retro-Reskin-Project
A continually updating project to reskin Windows 11 to older versions of Windows. Currently serves as a compilation of different open source tools
Version 0.1: Exclusively manual. There will be continued updates streamlining the package to be a singular executable file united by a series of batch scripts. But for now, the below is as an ar
## Tools

Taskbar skins: https://retrobar.net/
Everything else: https://winaerotweaker.com/

## Assets

Soundbank: https://winsounds.com/windows-7-default-sounds/
Background: https://www.reddit.com/r/pcmasterrace/comments/23qpse/in_honor_of_windows_xp_i_made_a_4k_version_of/

## Tutorials wrt System Sounds
https://www.lifewire.com/change-system-sounds-in-windows-11-5193804

https://www.elevenforum.com/t/enable-or-disable-startup-sound-in-windows-11.85/

https://learn.microsoft.com/en-za/answers/questions/4067434/how-would-one-change-the-boot-up-sound-on-windows

## Warnings

Do NOT under any circumstances follow step one of the reply posted by Anonymous in the Microsoft Tutorial. It will cause severe defects to your UI and needs a restore point reload.
The defects include, among other things, the disappearance of most System related icons, a broken File Explorer UI which is missing the left side navigation bar, and inability to open certain file types without programmatic navigation via CLI

Do NOT touch the System Resources folder and imageres.dll.mun unless you know how to crack TrustedInstaller in Windows, probably through registry keys. Still not worth a shot. Dont ask how I know this. Follow step 2 and 3 only where you change the ExcludeFromCPL reg value to 0 for all reg directory files you want within that directory only, and within SystemSound Menu simply check on the box: Play Startup Sound

## Appendix


1. The startup sound itself has to be added through WinAero Tweaker and not System Sounds: https://winaero.com/change-startup-sound-windows-10/

2. Winaero tweaker allows you to enable old Windows Apps such as Classic Sticky Notes and the old Windows Games Suite: The links can be accessed from within the WinAero console itself but here's one of the links for ref: https://winaero.com/get-windows-7-games-for-windows-10/

3. If you are a stickler for sounds syncing this is not your tool. If you reshell the system UI and Sounds with your desired sounds, note that the sounds and loading may not always be in sync by up to one second though this is purely a minor cosmetic issue and occurs irregularly. 

4. I strongly recommend looking at debloat settings, such as disabling Windows 10/11 era pop-ups, auto updates and bloatware

5. In addition you can get additional context options not just via File Explorer but advanced diagnostics output (literally just verbose logon/logoff/shutdown/startup serial outputs). Note that the more you modify File Explorer via WinAero Tweaker, the longer RetroBar will take to load due to the boot order sequence of UI. This has zero impact on functionality and your Windows 10/11 Taskbar will load immediately upon startup, to be reshelled by Retrobar in up to a minute at worst. This effect stacks with programs that modify the startup loading process such as custom screensaver skins via programs like Lively Wallpaper which despite only being in use during screentimeout, are still booted passively upon startup


## Goals for Next Patch: 0.5: 

Currently working on a crack to re enable shutdown sounds. I have been facing minimal succcess with this.
I will also streamline all audio and picture assets into their own component folders and issue more detailed directions and potentially a video

Fixing corrupted System files 
=============================

## The Problem

Windows system files can get corrupted if your device is not shut down correctly (using the hardware buttons) 
or loses power during a shutdown.

This can cause all sorts of issues, from 
- mild visual bugs, to 
- inability to log in to your account

In our case, after logging on to the affected user account (`ashle`), we found that windows explorer was perpetually crashing and restarting, making it very difficult to do anything while logged in.

----

## The Solution

Troubleshooting corrupted Windows System files is extremely difficult.
If your corruption is bad, the tools used to repair the corruption could also be corrupt themselves.

### Using SFC

Windows has a tool for checking the integrity of (and repairing) system files, called the *System File Checker* (SFC). 

To use it, do the following:

- Open up an administrator command prompt
- Type `sfc /scannow`

This command will attempt to scan and repair your Windows failes.

If it fails, you have bigger problems. 

### Using DISM

If a Windows image becomes unserviceable, you can use the Deployment Imaging and Servicing Management (DISM) tool to update the files and correct the problem.

For example, you would use DISM to fix Windows component store corruption when a sfc /scannow command is unable to repair corrupted or modified system files because the component store (source) is corrupted. SFC should be able to repair the files afterwards.

Run the following: 

    $ DISM /Online /Cleanup-image /StartComponentCleanup
    $ DISM /Online /Cleanup-image /RestoreHealth

#### Notes on the above 

The instructions outlined above to use DISM will repair any issues with the local hidden image, but they won't fix any problems with the actual installation of Windows 10. 

However, now that you have a healthy image, you can use it with the System File Checker to repair common issues preventing your device from running correctly.

#### Expected Results

- If DISM runs correctly, it should take around 20 minutes to complete and show no errors.

- If DISM gets stuck, you may need to reboot and try again, perhaps using the offline recovery and pointing DISM at a fresh Windows 10 ISO to use.

- If DISM fails immediately, you could have drive corruption. If this is the case, try running CHKDSK after a reboot (more on this below.)

----

## Log Files

If any of the windows repair tools fail, their logs will be available here and will provide more detailed insight as to why the tools failed.

- *CBS Log File* - `C:\Windows\Logs\CBS`
- *DISM Log File* - `C:\Windows\Logs\DISM`

## Useful Links

- [Running CHKDSK After a reboot](https://www.windowsdigitals.com/how-to-run-chkdsk-windows-10-cmd-before-boot/)
- [What to do if SFC doesn't work at all](https://www.infopackets.com/news/9620/how-fix-sfc-scannow-fails-wont-complete#Parse_the_CBS.log_File_if_System_File_Checker_Fails)
- [Performing a manual repair with a Windows 10 ISO](https://www.tenforums.com/performance-maintenance/31463-dism-restorehealth-error-0x800f081f.html)
- [Performing an automatic repair with a Windows 10 ISO](https://answers.microsoft.com/en-us/windows/forum/all/hopeless-with-windows-10-the-infamous-error/856b45f2-86d6-43a9-a451-391ee12ad4b3)
- [How to fix a failed SFC SCANNOW](https://www.partitionwizard.com/partitionmagic/sfc-scannow-not-working.html)

----

## What we tried

#### Enable the administrator account:

- Log into the affected user
- Launch an administrator CMD prompt
- Enable the administrator account

#### Try scan and repair in safe mode:

- Reboot into safe mode
- Log in to the administrator account
- Launch admin CMD and attempt SFC /SCANNOW and DISM repairs (both failed)

#### Try scan and repair in normal mode:

- Reboot into normal mode
- Log in to the administrator account
- Launch admin CMD and attempt SFC /SCANNOW and DISM repairs (both failed)

The DISM RestoreHealth command failed with:

```Error 23: Cyclic redundancy check```

Which indicates the harddrive / filesystem is corrupt in certain places.
To fix this, we ran a CHKDSK on reboot.

    $ chkdsk C: /f /r /x

The system will ask if you want to check the drive on next reboot. 

    $ Y
    $ (press enter)
    $ shutdown /r

The system will now reboot and begin checking your disk.
If it succeeds, it should boot into your user account successfully.

#### Running SFC and DISM again

At this point, the pc rebooted back into the administrator account.
After opening a new administrator terminal, we ran the following:

    $ sfc /scannow

This command completed successfully. Progress!

Let's try DISM:

    $ DISM /Online /Cleanup-image /RestoreHealth

Dism seems to run, however it ended up getting stuck at the 22 minute mark, 83.9%.

We then get the following error:

```
DISM Failed. No operation was performed.
For more information, review the log file.

The DISM log file can be found at C:WINDOWS\Logs\DISM\dism.log
```

Not so great!

So let's try something else.

#### Running DISM from an ISO Image

- Read: [How to point DISM at an ISO image](https://www.windowscentral.com/how-use-dism-command-line-utility-repair-windows-10-image)

We then downloaded the latest Windows 10 ISO using the Windows Installation Media creation tool.

You can run DISM while pointing at the ISO. Since we mounted the ISO on drive `G:`, we run the following command:

```
Dism /Online /Cleanup-Image /RestoreHealth /Source:wim:G:\sources\install.wim:1 /limitaccess
```

Looks promising. DISM is working a lot faster than before...

Nope, didn't work. 
Our windows installation media is newer and uses an ESD file. 
Let's try that again.

```
Dism /Online /Cleanup-Image /RestoreHealth /Source:wim:G:\sources\install.esd
```

## Other Issues

- [NVIDIA Graphics Drivers did not install control panel correctly](https://forums.tomshardware.com/threads/nvidia-controll-panel-not-found-solved.3454368/)


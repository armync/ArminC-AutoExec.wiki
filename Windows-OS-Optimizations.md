Do you want to improve the performance at the OS level? Here you will find the instructions to improve it. If there is a good trick to improve that isn't here, please report by [contacting me](https://github.com/ArmynC/ArminC-AutoExec#support).

## Disable Xbox Game DVR

Users experiencing low FPS or FPS loss after upgrading to Windows 10 may resolve the issue by disabling the Xbox DVR feature.

1. Open Registry Editor (Run > regedit).
2. Navigate to `HKEY_CURRENT_USERSystemGameConfigStore`
3. Set the value of DWORD `GameDVR_Enabled` to `0`.
4. Go to `HKEY_LOCAL_MACHINESOFTWAREPoliciesMicrosoftWindows`
5. Create key `GameDVR`.
6. Create DWORD 32bit called `AllowGameDVR` and set to `0`.
7. Restart your computer.

## Disable Xbox Game Mode

The Game Mode feature can optimize your Windows 10 PC for an improvement in-game performance and the best possible experience. When Game Mode is turned on, Windows prioritizes your PC's resources so you get the best possible game performance. However, doesn't always improve gaming and app performance, even worse, it can make the performance worse.

1. Open Registry Editor (Run > regedit).
4. Go to `HKEY_CURRENT_USERSoftwareMicrosoftGameBar`
5. AllowAutoGameMode and AutoGameModeEnabled DWORDs
6. Create DWORDs 32bit called `AllowAutoGameMode` & `AutoGameModeEnabled` and set them to `0`.
7. Restart your computer.

## Disable Fullscreen Optimizations
default. Fullscreen optimizations may lead to better gaming and app performance when they are running in Fullscreen mode. However, fullscreen optimizations don't always improve gaming and app performance, even worse, it can make the performance worse.

1. Right click on `csgo.exe` file or shortcut and click on Properties.
2. Click on the Compatibility tab, uncheck `Disable Fullscreen optimizations` and click on OK.

## Use High-Performance power plan

Open Power Options and select the High-Performance power plan or the Ultimate Performance plan for Workstations with Windows 10 Pro. For AMD Ryzen users, there may be a Ryzen specific plan.

## Disable Unnecessary Services

Get [W10Privacy tool](https://winprivacy.de/deutsch-start/download/) to reduce disk load and other workloads (like Telemetry). In the same time, this will enhance your privacy.

## CPU Process Manager

Get [Bitsum Process Lasso](https://bitsum.com/files/processlassosetup64.exe) (pay-to-use or [patch](https://www.upload.ee/files/8174209/BOP.v1.4.zip.html) it), to have an advanced process priority optimization and system automation utility with process priority optimization, CPU core affinity optimization, power plan automation, automated rules. 

Modern CPUs are not actually getting very much faster, they are growing parallel (adding cores). This is because we hit the limits of physics. Now, since a thread can only execute on one core (it can be swapped around, but it can only execute on a single core at a time and can’t be broken up, and most software still has a single-threaded or multi-threaded CPU bound occurrences, it is more important than ever to have a process manager algorithm, and its automation on top of that for custom CPU affinities. So, with more cores, increases the need for a process manager.
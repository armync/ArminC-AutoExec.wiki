Game [Launch options](https://support.steampowered.com/kb_article.php?ref=1040-JWMT-2947) can be used to change game settings before running the game. Launch options allow the user to supersede internal settings of the game. This is an effective means to recover from incompatible video settings and well as troubleshooting a wide range of issues. They are used in all Valve's [Source-Engine](https://developer.valvesoftware.com/wiki/Command_Line_Options#Source_Games) games

Many Console Commands can function as a launch option by adding a "+" in front of the console command, but some cannot be used in this fashion.

**Recommended**: `-novid -tickrate 128 -d3d9ex`

* **-novid**: When loading the game, the intro Valve video will not play.
* **-tickrate**: Specifies [Server-Tickrate](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking) (only offline servers).
* **-d3d9ex**: Enable the [DirectX 9Ex](https://docs.microsoft.com/ro-ro/windows/desktop/direct3darticles/direct3d-9ex-improvements) which is an extension of DirectX 9 that lets the Desktop Window Manager in Windows handle the rendering of windowed processes. Flip Mode Present reduces system memory usage by reducing the number of reads and writes by the Direct3D runtime for the windowed frame composition by DWM. This reduces the system power consumption and overall memory usage (by up to 40%). By this, the tabbing will be faster.

## Common Launch Options

These launch options apply to Source engine games only. They do not apply to most third party games.

* **-autoconfig**: Restores video and performance settings to default for the current hardware detected. Ignores settings inside any .cfg files until this parameter is removed.
* **-dev**: Enables developer mode. Also disables the automatic loading of menu background maps and stops the quit dialog from appearing on exit.
* **-condebug**: Logs all console output into the console.log text file.
* **-console**: Starts the game with the developer console enabled.
* **-toconsole**: Starts the engine directly in the console, unless a map is specified with +map.

###### These launch options may be creating an improper video mode, which is not preferred by the material system and can reduce performance. Try applying these options through the settings window instead or use them only when are explicitly needed:

* **-fullscreen**: Forces the engine to start in Fullscreen mode.
* **-windowed** or **-sw**: Forces the engine to start in windowed mode.
* **-w <width>**: Forces the engine to start with resolution set to <width>.
* **-h <height>**: Forces the engine to start with resolution set to <height>. This launch option does not need to be set in the presence of -w. The width value will determine the height automatically.
* **-noborder**: When used with the game set to windowed mode, will make the game act as if in Fullscreen mode (no window border).

## Unnecessary Launch Options

These launch options in most cases aren't useful. Use them only if there is an explicit need due to a non-functional application from the configuration.

* **-mat_queue_mode**: It forces the multicore rendering state, but, this _ArminC AutoExec_ already has it enabled.
* **-refresh** or **-hz**: It forces a specific refresh rate, but the game already run at the default monitor's refresh rate.
* **+exec**: It executes specific config file immediately after the engine is loaded, but the game already execute it at startup.

## Misconcepted Launch Options

These launch options in most cases aren't useful. Try to avoid them unless there is an explicit need. In fact, Valve (employees) doesn't recommend them. Here are the brief explanations.

* **-high**: A high-priority thread should execute for a brief time, and only when it has time-critical work to perform.
* **-threads**: It is better to let the engine decide how many threads it spawns.
* **-nod3d9ex**:  Disable the [DirectX 9Ex](https://docs.microsoft.com/ro-ro/windows/desktop/direct3darticles/direct3d-9ex-improvements) which is an extension of DirectX 9 that lets the Desktop Window Manager in Windows handle the rendering of windowed processes. [OBSOLETE COMMAND - already disabled]
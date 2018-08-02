## What are the Launch Options?

Game [Launch options](https://support.steampowered.com/kb_article.php?ref=1040-JWMT-2947) can be used to change game settings before running the game. Launch options allow the user to supercede internal settings of the game. This is an effective means to recover from incompatible video settings and well as troubleshooting a wide range of issues. They are used in all Valve's [Source-Engine](https://developer.valvesoftware.com/wiki/Command_Line_Options#Source_Games) games

Many Console Commands can function as a launch option by adding a "+" in front of the console command, but some cannot be used in this fashion.

**Recommended**: `-novid -tickrate 128`

* **-novid**: When loading the game, the intro Valve video will not play.
* **-tickrate**: Specifies [Server-Tickrate](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking) (only offline servers).

## Common Launch Options

These launch options apply to Source engine games only. They do not apply to most third party games.

* **-autoconfig**: Restores video and performance settings to default for the current hardware detected. Ignores settings inside any .cfg files until this parameter is removed.
* **-dev**: Enables developer mode. Also disables the automatic loading of menu background maps and stops the quit dialog from appearing on exit.
* **-condebug**: Logs all console output into the console.log text file.
* **-console**: Starts the game with the developer console enabled.
* **-toconsole**: Starts the engine directly in the console, unless a map is specified with +map.

###### These launch options may be creating an improper video mode, which is not preferred by the material system and can reduce performance. Try settings these options through the settings window instead or use then only when are explicit needed:

* **-fullscreen**: Forces the engine to start in fullscreen mode.
* **-windowed** or **-sw**: Forces the engine to start in windowed mode.
* **-w <width>**: Forces the engine to start with resolution set to <width>.
* **-h <height>**: Forces the engine to start with resolution set to <height>. This launch option does not need to be set in the presence of -w. The width value will determine the height automatically.
* **-noborder**: When used with the game set to windowed mode, will make the game act as if in fullscreen mode (no window border).

## Misconcepted Launch Options

These launch options in most cases aren't usefull. Try to avoid them unless there is an explicit need. In fact, Valve (employees) don't recommend them. Here are the brief explanations.

* **-threads**: It is better to let the engine decide how many threads it spawns.
* **-nod3d9ex**:  [DirectX 9Ex](https://docs.microsoft.com/ro-ro/windows/desktop/direct3darticles/direct3d-9ex-improvements) is an optimized version of DirectX 9 that lets the Dekstop Window Manager in Windows handle the rendering of windowed processes. It is forced enabled, this parameter is obsolete.
* **-high**: A high-priority thread should execute for a brief time, and only when it has time-critical work to perform.
* **-mat_queue_mode**: This is already included in the config. Shouldn't be used as parameter.
* **-refresh** or **-hz**: It force a specific refresh rate but, the game already run at the default monitor's refresh rate. Use it only when is explicit needed.
* **+exec**: It execute specific config file immediately after the engine is loaded, the game already execute it at the startup. Use it only when is explicit needed.
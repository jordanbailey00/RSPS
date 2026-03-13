<div align="center">
<h1>Void</h1>
<a href="https://github.com/GregHib/void">
  <img src="https://github.com/user-attachments/assets/93ad1d53-ac07-4e57-82b4-94a3e38e39ad" alt="void">
</a>

[![Release](https://github.com/GregHib/void/actions/workflows/create_release.yml/badge.svg)](https://github.com/GregHib/void/actions/workflows/create_release.yml)
[![Docker](https://img.shields.io/badge/Docker-latest-blue.svg?logo=docker)](https://hub.docker.com/r/greghib/void)
[![Codecov](https://codecov.io/gh/GregHib/void/graph/badge.svg?token=7W6PTSHUTT)](https://codecov.io/gh/GregHib/void)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.20-blue.svg?logo=kotlin)](http://kotlinlang.org)
[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

<h1>RuneScape Revived</h1>

<p>Rediscover 2011 RuneScape with modern server emulation at your fingertips.</p>

<a href="#features">Features</a> &nbsp;&bull;&nbsp;
<a href="#quick-setup">Quick setup</a> &nbsp;&bull;&nbsp;
<a href="#development">Development</a> &nbsp;&bull;&nbsp;
<a href="https://rune-server.org/runescape-development/rs-503-client-and-server/projects/697260-void-634-a.html" target="_blank">Blog</a> &nbsp;&bull;&nbsp;
<a href="https://github.com/GregHib/void/wiki">Documentation</a> &nbsp;&bull;&nbsp;
<a href="https://github.com/GregHib/void/issues">Bugs</a> &nbsp;&bull;&nbsp;
<a href="https://greghib.github.io/void-map/">World Map</a>

![void in game picture](https://github.com/user-attachments/assets/fe515ae5-3ae9-4251-a17c-064d7f514579)

</div>

## Features

* **High-performance**: Capable of supporting thousands of concurrent players.
* **Rich content**: Offers a wide range of emulated content.
* **AI player characters**: Introduced intelligent player bots to enhance immersion.
* **User-friendly**: Simplifies content creation with [scripts](https://github.com/GregHib/void/wiki/scripts) eliminating the need for complex integration.
* **Lightweight**: Memory usage under 300MB in low-memory mode.
* **Customisable**: Personalise your gameplay by tweaking settings in the `game.properties` file or modifying the code to suit your preferences.

## Quick setup

1. Make sure you have [java 21 or above installed](https://adoptium.net/temurin/releases/?package=jre). (`java --version` on command line)
2. Extract the [latest void.zip released bundle](https://github.com/GregHib/void/releases) into a directory.
3. Extract the [latest pre-modified game files cache.zip](https://mega.nz/folder/ZMN2AQaZ#4rJgfzbVW0_mWsr1oPLh1A) into `/data/cache/`.
4. Run either the `run-server.bat` on Windows, or `run-server.sh` on Linux.

   You should see `[Main] - Void loaded in 2349ms` to show the server is up and running correctly.

   > Ctrl + C to exit and shutdown the server when running from a command line terminal.

5. Run the [latest client.jar](https://github.com/GregHib/void-client/releases) and login with any username and password to create a new account.

For more details see the full [Installation Guide](https://github.com/GregHib/void/wiki/installation-guide).

> [!NOTE]
> For common problems see the [Troubleshooting Guide](https://github.com/GregHib/void/wiki/Troubleshooting).

## Development

It is recommended to use IntelliJ IDEA to develop with Void.
The community edition can be downloaded for free from the [jetbrains website.](https://www.jetbrains.com/idea/download/)
See [the installation guide](https://www.jetbrains.com/help/idea/installation-guide.html) for more instructions.

Once opened the IDE click the `Clone Repository` button or `File | New | Project from version control... |` if in the full application.

Selecting `git` version control and entering the void project URL Found under the `<> Code` button on the [GitHub page](https://github.com/GregHib/void).
- `git@github.com:GregHib/void.git` if you have [GitHub authentication setup](https://docs.github.com/en/authentication).
- `https://github.com/GregHib/void.git` if you don't have SSH authentication.

> [!NOTE]
> When git is not installed it will display an error and the option to "Download and install", click this and retry the previous step.
> Click "Trust Project" if also asked.

Press "clone" and after the download is complete the project will be opened for you.

Under `Project Structure... | Project` settings set `SDK` to JDK 21+ (download as needed) and let it index.

Run the following command in the terminal to set up Gradle or close and re-open the project to trigger IntelliJ's `Open as Gradle Project` popup.

```bash
./gradlew build -x test
```

Extract the [cache files](https://mega.nz/folder/ZMN2AQaZ#4rJgfzbVW0_mWsr1oPLh1A) into a new directory called `/cache/` inside of the `/data/` directory.

> [!NOTE]
> `WorldTest`-based game tests, including the RSPS-backed Fight Caves behavioral suite, require the cache to be available at `RSPS/data/cache/` and will fail fast if `main_file_cache.dat2` is missing. See [Fight Caves demo preflight](./docs/fight_caves_demo_preflight.md).

From here you can navigate in the left panel to `/game/src/main/kotlin/` (Or Ctrl/Cmd + N for class search) where you will find [Main.kt](./game/src/main/kotlin/Main.kt) which you should be able to right-click and run.

You can also run in the command line using the gradle wrapper.

```bash
./gradlew run
```

### Fight Caves Demo Bring-up

For the RSPS-backed Fight Caves demo profile, run:

```bash
./gradlew :game:runFightCavesDemo
```

Then launch the headed client from native Windows using the runbook at [docs/fight_caves_demo_stock_client_runbook.md](./docs/fight_caves_demo_stock_client_runbook.md).

For repeated headed bring-up after Phase 7A, there is also a repo-owned convenience launcher:

```bash
./scripts/run_fight_caves_demo_client.sh
```

That launcher auto-resolves the current WSL IP for this machine and supports zero-touch headed bring-up.

After PR 7B.1 the default repeated-bring-up path is:

- a convenience-built `void-client-fight-caves-demo.jar`
- launcher-side RSPS cache sync into the Windows client cache
- launcher-side Windows preferences seeding to avoid the blocking `Auto setup` screen
- direct convenience-path auto-login without any manual setup/login step
- visible loading window and moving loading bar during bootstrap without exposing the login screen
- stable disposable default credentials when no username/password are provided

The stock release jar remains available as a fallback:

```bash
./scripts/run_fight_caves_demo_client.sh --stock-jar
```

Zero-touch example:

```bash
./scripts/run_fight_caves_demo_client.sh --username jordantest01 --password pass123
```

Default zero-touch example:

```bash
./scripts/run_fight_caves_demo_client.sh
```

Current machine-specific note:

- use the WSL IP path, not `127.0.0.1`
- bring-up is now materially faster than the earlier multi-minute update/setup path, but it is still not yet only a few seconds total end to end on this machine
- the current measured zero-touch path is about 29 seconds on this machine, with the remaining delay dominated by legacy client bootstrap and post-login world init
- the current bootstrap breakdown is documented in [docs/fight_caves_demo_bootstrap_debug.md](./docs/fight_caves_demo_bootstrap_debug.md)
- the current death/recycle continuity follow-up is documented in [docs/fight_caves_demo_session_continuity_validation.md](./docs/fight_caves_demo_session_continuity_validation.md)

Headed demo artifacts and validation outputs are documented at [docs/fight_caves_demo_observability.md](./docs/fight_caves_demo_observability.md).

The first Phase 8 headed backend-control smoke path is documented at [docs/fight_caves_demo_backend_control_smoke.md](./docs/fight_caves_demo_backend_control_smoke.md).

The first live headed backend-control validation result is recorded at [docs/fight_caves_demo_backend_control_validation.md](./docs/fight_caves_demo_backend_control_validation.md).

The first live headed replay validation result is recorded at [docs/fight_caves_demo_headed_replay_validation.md](./docs/fight_caves_demo_headed_replay_validation.md).

The first live headed checkpoint-inference validation result is recorded at [docs/fight_caves_demo_live_checkpoint_validation.md](./docs/fight_caves_demo_live_checkpoint_validation.md).

Once the server is up and running; download one of the [prebuilt client.jars](https://github.com/GregHib/void-client/releases) or set up the [void-client repository](https://github.com/GregHib/void-client/) and run to log into the game.

Don't forget to check out our [Contributing guidelines](./CONTRIBUTING.md) before submitting your first pull request!

Formatting is done with spotless but should align with IntelliJ's default formatting. To be certain run:

```bash
./gradlew spotlessApply
```

> [!TIP]
> There are instructions on how to [build your own client](https://github.com/GregHib/void/wiki/client-building) and [build your own cache](https://github.com/GregHib/void/wiki/cache-building)!

## Documentation

For further guides on how to write content please refer to the [Void Wiki](https://github.com/GregHib/void/wiki/).

## Bugs

If you run into any problems or find any bugs please report them by creating a [New Issue on our Issues Page](https://github.com/GregHib/void/issues) describing the problem, so it can be fixed.

## Thanks to

* All contributors
* Kris - [osrs-docs](https://osrs-docs.com/)
* Ebp90
* Jarryd
* Tomm - [RSMod Pathfinder](https://github.com/rsmod/rsmod)
* Graham - [OpenRS2](https://archive.openrs2.org/)

[![image](https://resources.jetbrains.com/storage/products/company/brand/logos/jb_square.svg)](https://jb.gg/OpenSourceSupport)

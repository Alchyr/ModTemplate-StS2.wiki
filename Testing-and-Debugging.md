# Testing Multiplayer Locally

### Initial Setup
Create a file named `steam_appid.txt` in your sts2 directory with the contents `2868840`. This allows launching the game without going through Steam.

### Launching Instances

- **Host**: Launch the game with the `-fastmp host_standard` command line argument. 

- **Client**: Launch the game with the `-fastmp join` argument. After a brief delay, it will join your other game.

### Testing with 3+ Players

To test with more than 2 players, you will additionally need to pass the `-clientId` argument for the additional clients. The default clientId is 1000. For example, to have a 3rd player join use the arguments `-fastmp join -clientId 1001`. and `-clientId 1002` for the 4th player.

### Scripting

Below are example scripts that run the number of instances specified as a command line argument. You'll most likely have to adjust the path to the sts2 executable.

**Windows**
```bat
setlocal enabledelayedexpansion

start "" "SlayTheSpire2.exe" -fastmp host_standard

set /A NUM_CLIENTS=%1-2

for /L %%i in (0,1,!NUM_CLIENTS!) do (
    set /A CID=1000+%%i
    start "" "SlayTheSpire2.exe" -fastmp join -clientId !CID!
)
```

**Linux/Mac**
```bash
#!/usr/bin/env bash

./SlayTheSpire2 -fastmp host_standard &

for ((i=0; i<($1-1); i++)); do
    cid=$((1000 + i))
    ./SlayTheSpire2 -fastmp join -clientId "$cid" &
done

wait
```

# Attaching a Debugger

### Initial Setup

Create a file named `steam_appid.txt` in your sts2 directory with the contents `2868840`. This allows launching the game without going through Steam.

### Copying the `pdb`

In order for breakpoints to work correctly, you need to copy the `pdb` to the folder where your mod's `dll` is. You can do it manually, or add the following to the end of your `CopyToModsFolderOnBuild` Target in your `.csproj` (assuming you're using the ModTemplate)
```xml
<Copy SourceFiles="$(TargetDir)$(TargetName).pdb" DestinationFolder="$(ModsPath)$(MSBuildProjectName)/" />
```

### Creating a Launch Profile 

In Rider, go to Run / Debug Configuration > Edit Configurations. Click Add New Configuration (+) > .Net Executable, and fill out the Executable and Working Directory. Then click OK.

![](https://github.com/pikcube/Setting-Up-the-Slay-the-Spire-2-Debugger/blob/main/riderconfig.png)


<details>
<summary><h4>Visual Studio</h4></summary>
In Visual Studio, go to Menu > Debug > Debug Properties and fill out the Executable and Working Directory.

![](https://github.com/pikcube/Setting-Up-the-Slay-the-Spire-2-Debugger/blob/main/visualstudioconfig.png)

</details>

### Launching the Game
At this point, you should be able to launch sts2 from the configuration you've created.

### Enabling External Source Debugging

This will allow you to step into code from other mods or sts2 itself.

In Rider, go to Settings > Build, Execution, Deployment > Debugger > .Net Languages, and enable Enable external source debug

![](https://github.com/pikcube/Setting-Up-the-Slay-the-Spire-2-Debugger/blob/main/enableExternalRider.png)

<details>
<summary><h4>Visual Studio</h4></summary>
In Visual Studio, go into Menu > Tools > Options > Debugging > General, and Disable Enable Just My Code

![](https://github.com/pikcube/Setting-Up-the-Slay-the-Spire-2-Debugger/blob/main/enableExternalVS.png)
</details>
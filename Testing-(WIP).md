# Testing Multiplayer Locally

### Initial Setup

Create a file named `steam_appid.txt` in your sts2 directory with the contents `2868840`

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

WIP
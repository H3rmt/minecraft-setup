# Minecraft Setup

Linux installer for a NeoForge 1.21.1 server. Download and run it:

```sh
wget -O minecraft.sh https://raw.githubusercontent.com/H3rmt/minecraft-setup/main/minecraft.sh
chmod +x minecraft.sh
./minecraft.sh install
```

### Mods

Add one direct Modrinth download URL per line to `mods.urls`, beside the script.
For example, these two performance mods are also listed in `examples/mods.urls`:

```text
https://cdn.modrinth.com/data/uXXizFIs/versions/x7kQWVju/ferritecore-7.0.3-neoforge.jar
https://cdn.modrinth.com/data/gvQqBUqZ/versions/DDUrRVCA/lithium-neoforge-0.15.4%2Bmc1.21.1.jar
```

Run `./minecraft.sh update-mods` to download the listed mods and refresh the lock file.
It stops the server while updating, then starts it again only if it was running
before the command.

The installer schedules one backup per day at 05:00 (Europe/Berlin), with up to
10 minutes of timer jitter. The server is stopped before the backup and started
again afterward, including if the backup fails. `BACKUP_SCHEDULE` in
`server.conf` can be changed to adjust the schedule.

Server data lives in `/opt/minecraft`; `server.conf`, `mods.urls`, and
`mods.lock.tsv` live beside the script.

Useful commands: `status`, `logs`, `console`, `backup`, `console <command?>` (for example, `./minecraft console "tp player 12 12 12"`), and
`config-git <git arguments>` (for example, `./minecraft.sh config-git status`).

Run `./minecraft.sh` with no arguments to see the full command list.

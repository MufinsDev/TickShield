<p align="center">
  <img src="images/banner.png" alt="TickShield, anticheat for Paper" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="images/buttons/download.png" alt="Download TickShield" height="44"></a>
  <a href="https://modrinth.com/plugin/packetevents"><img src="images/buttons/packetevents.png" alt="Get PacketEvents" height="44"></a>
  <a href="../../issues/new/choose"><img src="images/buttons/report.png" alt="Report a problem" height="44"></a>
</p>

TickShield watches what every player does, tick by tick, and compares it with what the game allows. Whoever flies, hits from too far or builds without looking is moved back, stopped or kicked. It is made for Paper 26.1 to 26.4.1.

<table>
  <tr>
    <td width="60"><img src="images/logo.png" width="40" alt=""></td>
    <td width="360"><b>33 checks</b><br>Movement, combat, building, packets and inventory.</td>
    <td width="60"><img src="images/icons/menu.png" width="40" alt=""></td>
    <td width="360"><b>Menu in the game</b><br>Turn checks on and off, change limits, look at players.</td>
  </tr>
  <tr>
    <td width="60"><img src="images/icons/discord.png" width="40" alt=""></td>
    <td width="360"><b>Discord messages</b><br>Reports in your channel through a webhook.</td>
    <td width="60"><img src="images/icons/files.png" width="40" alt=""></td>
    <td width="360"><b>Log files</b><br>Sorted by nick, by hack and by day.</td>
  </tr>
  <tr>
    <td width="60"><img src="images/icons/ban.png" width="40" alt=""></td>
    <td width="360"><b>Your own ban command</b><br>Works with LiteBans, EssentialsX and others.</td>
    <td width="60"><img src="images/icons/languages.png" width="40" alt=""></td>
    <td width="360"><b>Four languages</b><br>English, Czech, German, Polish, or add your own.</td>
  </tr>
</table>

<p align="center">
  <img src="images/menu.png" alt="TickShield menu in the game" width="300">
</p>

## <img src="images/icons/install.png" width="26" alt=""> Installation

1. Download `TickShield-1.0.0.jar` from [Releases](../../releases/latest).
2. Download [PacketEvents](https://modrinth.com/plugin/packetevents) 2.15.0 or newer. It is free and TickShield cannot run without it.
3. Put both files into the `plugins` folder and restart the server. Do not use `/reload`.
4. Join as an operator and run `/tickshield`.

You need Paper 26.1 to 26.4.1 and Java 25. Spigot and Folia are not supported.

On 26.4.1 the console shows a warning that PacketEvents supports only 26.4.0. TickShield was tested on 26.4.1 and works, so you can ignore it.

## <img src="images/icons/update.png" width="26" alt=""> Updates

TickShield looks here on GitHub for a new version. It tells you in the console and tells admins when they join. Nothing is downloaded by itself.

To update, replace the JAR and restart the server. New options are added to `config.yml`, `webhook.yml` and the language files, your settings stay and the old files are saved to `plugins/TickShield/backups`. You can see all changes in the [changelog](CHANGELOG.md).

## <img src="images/icons/files.png" width="26" alt=""> Files

| File | What it is for |
|---|---|
| `config.yml` | Language, colors, punishments, ban command, checks |
| `webhook.yml` | Discord messages |
| `lang/` | Texts in English, Czech, German and Polish. You can add your own language. |
| `logs/players/<nick>.log` | Everything one player was flagged for |
| `logs/hacks/<check>.log` | Everyone flagged by one check |
| `logs/daily/<date>.log` | Everything that happened that day |

Every option is explained in the file. You can look at [config.yml](config/config.yml) and [webhook.yml](config/webhook.yml) here. After a change run `/tickshield reload`.

## <img src="images/icons/commands.png" width="26" alt=""> Commands

`/ts` and `/anticheat` work too.

| Command | Description | Permission |
|---|---|---|
| `/tickshield help` | Shows all commands | `tickshield.use` |
| `/tickshield menu` | Opens the menu | `tickshield.use` |
| `/tickshield alerts` | Turns your alerts on or off | `tickshield.use` |
| `/tickshield info <player>` | Ping, version and violations | `tickshield.use` |
| `/tickshield logs <player>` | Last records of a player | `tickshield.use` |
| `/tickshield hacklog <check>` | Last players caught by a check | `tickshield.use` |
| `/tickshield checks` | List of all checks | `tickshield.use` |
| `/tickshield toggle <check>` | Turns a check on or off | `tickshield.admin` |
| `/tickshield reset <player>` | Clears the violations of a player | `tickshield.admin` |
| `/tickshield language <code>` | Changes the language | `tickshield.admin` |
| `/tickshield webhook` | Sends a test message to Discord | `tickshield.admin` |
| `/tickshield antixray <1, 2, off>` | Changes Paper anti-xray, needs a restart | `tickshield.admin` |
| `/tickshield version` | Shows your version and looks for a new one | `tickshield.admin` |
| `/tickshield reload` | Reloads all settings | `tickshield.admin` |

`tickshield.alerts` receives alerts. `tickshield.bypass` turns checking off for a player. Operators have every permission except bypass, so they are checked too.

## <img src="images/icons/discord.png" width="26" alt=""> Discord

1. In Discord open the channel settings, then Integrations and Webhooks.
2. Create a webhook and copy its URL.
3. Paste it into `url` in `webhook.yml`.
4. Run `/tickshield reload` and `/tickshield webhook`.

Keep the URL secret. Anyone who has it can write to your channel.

## <img src="images/icons/ban.png" width="26" alt=""> Own ban command

Bans are off by default. Turn them on in `punishments.ban` and, if you use a ban plugin, set its command:

```yaml
ban-command: "tempban %player% %duration% %reason%"
```

Leave it empty to use the normal server ban.

## <img src="images/icons/limits.png" width="26" alt=""> What an anticheat cannot do

- **ESP and freecam** run only on the player's computer. The server cannot see them.
- **Subtle aim assist** that behaves almost like a human cannot be detected reliably.
- **Boats and horses:** movement checks skip players in vehicles.
- **Bedrock players** joining through Geyser are skipped by default.
- **NoSwing** works for clients up to 26.2. Newer clients no longer send the swing with a hit.

Watch the alerts for a few days before you turn bans on.

## <img src="images/icons/problems.png" width="26" alt=""> Problems and ideas

Did TickShield report an honest player, or did you find a bug? Read [how to help](CONTRIBUTING.md) and write it in [Issues](../../issues/new/choose). Report ways around the checks only privately, see [security](SECURITY.md).

## <img src="images/icons/license.png" width="26" alt=""> License

TickShield is free to use on your servers. Read [LICENSE](LICENSE) for the details. PacketEvents is a separate plugin by retrooper, licensed under GPL-3.0.

<p align="center">
  <img src="images/footer.png" alt="Made by Mufin's" width="100%">
</p>

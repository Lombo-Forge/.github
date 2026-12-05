<p align="center"><img src="banner.png" alt="Lombo Forge: small, sharp tools for self-hosted media" width="100%"></p>

<p align="center">
<b>Single-purpose, open-source tools for people who want to take their own Jellyfin server or media server to the next level.</b><br>
All of these apps install in minutes, and are easily expandable to the stretch of your imagination!
</p>

<p align="center">
<a href="#the-tools"><img src="https://img.shields.io/badge/tools-17-ff6a1a?style=flat-square" alt="17 tools"></a>
<a href="https://www.gnu.org/licenses/gpl-3.0.html"><img src="https://img.shields.io/badge/licence-GPL--3.0-3b2a20?style=flat-square" alt="GPL-3.0"></a>
<a href="https://jellyfin.org"><img src="https://img.shields.io/badge/for-Jellyfin-3b2a20?style=flat-square" alt="For Jellyfin"></a>
<a href="https://ko-fi.com/datlombardo"><img src="https://img.shields.io/badge/support-Ko--fi-ff6a1a?style=flat-square&logo=kofi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

<table>
<tr>
<td valign="top" width="33%"><b>Built for a reason</b><br><sub>Each tool solved a specific problem on a real server first. None was made to fill out a list.</sub></td>
<td valign="top" width="33%"><b>Proven in production</b><br><sub>Fourteen run the author's live server every day, with friends and family watching, on the same releases you download.</sub></td>
<td valign="top" width="33%"><b>Safe to try</b><br><sub>Dry run is the default: <code>doctor</code> checks your setup, <code>plan</code> shows what would happen, and nothing changes until you say so.</sub></td>
</tr>
</table>

## Where these come from

Every app here started as code inside one real media server: a Jellyfin server that friends and family use every day,
with Sonarr, Radarr, Seerr, Bazarr and Kavita around it. When a piece of that code had proved itself, it was pulled out,
made general, tested and released. The server then switched to the released version and deleted its own: fourteen of
these tools run it today, and about 5,000 lines of its home-grown code are gone.

So each one answers a problem that really happened there:

- an SSD full of titles nobody watches while the ones people do watch sit on the HDDs: **Tier**
- requests that were approved but never showed up: **Nudge**
- a TV playing for hours with nobody touching it: **Nap**
- new sign-ins from countries nobody on the server lives in: **Visa**
- backups that had never been restored: **Vault**

They are written with an AI coding assistant and held to the same bar as anything else on that server: tests in CI on
every change, a real run before every release, and a "Known limits" list in every README for what has not been tested.

## The tools

### Your library

Keep it tidy, small and complete.

<table>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-tier"><img src="cards/tier-tile.png" height="80" alt="LomboTier"></a>
<br><br>
Moves movies and seasons between SSD and HDD based on what people actually watch (mergerfs).
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20mergerfs-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · mergerfs">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-tier/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-tier?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-shrink"><img src="cards/shrink-tile.png" height="80" alt="LomboShrink"></a>
<br><br>
Re-encodes a library to H.265 on your main PC's graphics card, then swaps the smaller files in safely.
<br><br>
<img src="https://img.shields.io/badge/works%20with-ffmpeg%20%C2%B7%20a%20graphics%20card-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with ffmpeg · a graphics card">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-shrink/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-shrink?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-audit"><img src="cards/audit-tile.png" height="80" alt="LomboAudit"></a>
<br><br>
A weekly read-only report: missing episodes, duplicates, no English audio, low bitrate, transcodes.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20Sonarr%20%C2%B7%20Radarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · Sonarr · Radarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-audit/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-audit?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-genres"><img src="cards/genres-tile.png" height="80" alt="LomboGenres"></a>
<br><br>
Keeps one Jellyfin collection per genre, so every TV app can browse by genre.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-genres/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-genres?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-subs"><img src="cards/subs-tile.png" height="80" alt="LomboSubs"></a>
<br><br>
Finds titles Bazarr has had no subtitles for in over a week, and asks it to search again.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Bazarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Bazarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-subs/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-subs?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-saga"><img src="cards/saga-tile.png" height="80" alt="LomboSaga"></a>
<br><br>
Keeps Kavita collections for book series filled, from rules you write.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Kavita-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Kavita">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-saga/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-saga?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
</table>

### Requests and clean-up

Fewer "where's my show?" messages.

<table>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-gate"><img src="cards/gate-tile.png" height="80" alt="LomboGate"></a>
<br><br>
Approves small Seerr requests by itself, holds big TV requests for you, and pauses when space runs low.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Seerr%20%C2%B7%20Sonarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Seerr · Sonarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-gate/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-gate?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-nudge"><img src="cards/nudge-tile.png" height="80" alt="LomboNudge"></a>
<br><br>
Finds approved Seerr requests that never arrived, says why, and retries them.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Seerr%20%C2%B7%20Sonarr%20%C2%B7%20Radarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Seerr · Sonarr · Radarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-nudge/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-nudge?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-farewell"><img src="cards/farewell-tile.png" height="80" alt="LomboFarewell"></a>
<br><br>
A "Leaving soon" row in Jellyfin for titles about to be deleted, and a way to keep one longer.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20Maintainerr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · Maintainerr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-farewell/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-farewell?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
</table>

### People and playback

For a server you share with friends and family.

<table>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-nap"><img src="cards/nap-tile.png" height="80" alt="LomboNap"></a>
<br><br>
Asks "Still watching?", stops playback nobody is watching, and reports what woke your sleeping disks.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-nap/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-nap?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-visa"><img src="cards/visa-tile.png" height="80" alt="LomboVisa"></a>
<br><br>
Blocks new Jellyfin sign-ins from abroad, with travel windows for the trips you know about.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-visa/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-visa?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-invite"><img src="cards/invite-tile.png" height="80" alt="LomboInvite"></a>
<br><br>
Invite links for Jellyfin: a friend picks a name, a PIN and a profile picture.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-invite/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-invite?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-wrapped"><img src="cards/wrapped-tile.png" height="80" alt="LomboWrapped"></a>
<br><br>
A monthly and yearly viewing summary for Jellyfin, posted to Discord or any webhook.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20Playback%20Reporting-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · Playback Reporting">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-wrapped/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-wrapped?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-hangup"><img src="cards/hangup-tile.png" height="80" alt="LomboHangup"></a>
<br><br>
Frees Live TV tuner slots that Jellyfin keeps open after the viewer has gone.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20Live%20TV-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin Live TV">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-hangup/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-hangup?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-idle"><img src="cards/idle-tile.png" height="80" alt="LomboIdle"></a>
<br><br>
Finds Jellyfin accounts nobody has used for months, warns, and can disable them.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-idle/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-idle?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
</table>

### Look, backups and your own tool

<table>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf"><img src="cards/shelf-tile.png" height="80" alt="LomboShelf"></a>
<br><br>
A streaming-style home screen, collection rows and theme for Jellyfin's web client, as a plugin.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20plugin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin plugin">
<br><br>
<a href="https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/jellyfin-plugin-lomboshelf?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-vault"><img src="cards/vault-tile.png" height="80" alt="LomboVault"></a>
<br><br>
Encrypted config backups, with a restore drill that proves they restore.
<br><br>
<img src="https://img.shields.io/badge/works%20with-any%20folders%20%C2%B7%20age-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with any folders · age">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-vault/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-vault?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-jellyfin-template"><img src="cards/template-tile.png" height="80" alt="Template"></a>
<br><br>
Start your own Jellyfin companion app: tested and containerised, renamed in one command.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Python%20%C2%B7%20Docker-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Python · Docker">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-jellyfin-template/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-jellyfin-template?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
</tr>
</table>

## Up and running in a minute

Every container tool starts the same way: one compose service, a few settings in `.env`, then two commands.

```yaml
services:
  lombo-nudge:
    image: ghcr.io/lombo-forge/lombo-nudge:latest
    env_file: .env
    volumes:
      - ./data:/data
```

```sh
docker compose run --rm lombo-nudge doctor   # checks every setting and service
docker compose run --rm lombo-nudge plan     # shows what it would do; changes nothing
```

Happy with the plan? Set `DRY_RUN=false` and start it. Each README has the full quick start and its known limits.

## Go further with a coding agent

Every repo ships an `AGENTS.md` and skills, so a coding agent can install a tool into *your* stack, not just ours.
Open your own server's repository in a coding agent and ask it to wire a tool in following
[the map](https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md): cards and buttons in your own dashboard,
tools that hand work to each other, and the touches that make it feel like your server. Claude Code users can copy the
[`wire-into-my-server`](https://github.com/Lombo-Forge/lombo/tree/main/.claude/skills/wire-into-my-server) skill.

## Make your own

Start from the [template](https://github.com/Lombo-Forge/lombo-jellyfin-template): click **Use this template**, run one
script, replace one function. It is the base every tool here is built from, with ruff, strict mypy, pre-commit, tests and
CI already set up.

## Contributing

Bug reports, ideas and pull requests are welcome in any repo. The most useful report says what you ran and what happened;
[the testing checklists](https://github.com/Lombo-Forge/lombo/blob/main/docs/testing-checklists.md) are a good place to
start. The rules are short: [contributing](https://github.com/Lombo-Forge/.github/blob/main/CONTRIBUTING.md),
[security reports](https://github.com/Lombo-Forge/.github/blob/main/SECURITY.md) and the
[code of conduct](https://github.com/Lombo-Forge/.github/blob/main/CODE_OF_CONDUCT.md).

<sub>Everything here is GPL-3.0. Lombo Forge is not affiliated with or endorsed by the Jellyfin project; "for Jellyfin"
only says what the tools work with. The hub repository, <a href="https://github.com/Lombo-Forge/lombo">lombo</a>, holds the
plugin manifest, the brand and a one-page site.</sub>

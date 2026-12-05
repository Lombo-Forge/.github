<p align="center"><img src="banner.png" alt="Lombo Forge: small, sharp tools for self-hosted media" width="100%"></p>

<p align="center">
<b>Small, open-source tools for people who run their own Jellyfin server.</b><br>
Each one does one job, installs in a minute, and works without the others.
</p>

<p align="center">
<a href="#the-tools"><img src="https://img.shields.io/badge/tools-17-ff6a1a?style=flat-square" alt="17 tools"></a>
<a href="https://www.gnu.org/licenses/gpl-3.0.html"><img src="https://img.shields.io/badge/licence-GPL--3.0-3b2a20?style=flat-square" alt="GPL-3.0"></a>
<a href="https://jellyfin.org"><img src="https://img.shields.io/badge/for-Jellyfin-3b2a20?style=flat-square" alt="For Jellyfin"></a>
</p>

<table>
<tr>
<td valign="top" width="33%"><b>Running for real</b><br><sub>Fifteen of these run on the author's own server, with friends and family watching. They were built there first, then made general.</sub></td>
<td valign="top" width="33%"><b>Safe to try</b><br><sub>Dry run is the default: <code>doctor</code> checks your setup, <code>plan</code> shows what would happen, and nothing changes until you say so.</sub></td>
<td valign="top" width="33%"><b>Agent-ready</b><br><sub>Every repo ships an <code>AGENTS.md</code> and skills, so a coding agent can install a tool into <i>your</i> stack, not just ours.</sub></td>
</tr>
</table>

## The tools

### Your library

Keep it tidy, small and complete.

<table>
<tr>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-tier"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-tier/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-tier">LomboTier</a></h3>
Moves movies and seasons between SSD and HDD by what people actually watch.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20mergerfs-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · mergerfs">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-tier/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-tier?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-shrink"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-shrink/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-shrink">LomboShrink</a></h3>
Re-encodes a library to H.265 on your PC's graphics card, then swaps the smaller files in safely.
<br><br>
<img src="https://img.shields.io/badge/works%20with-ffmpeg%20%C2%B7%20a%20graphics%20card-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with ffmpeg · a graphics card">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-shrink/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-shrink?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-audit"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-audit/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-audit">LomboAudit</a></h3>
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
<a href="https://github.com/Lombo-Forge/lombo-genres"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-genres/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-genres">LomboGenres</a></h3>
One collection per genre, so every TV app can browse by genre.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-genres/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-genres?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-subs"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-subs/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-subs">LomboSubs</a></h3>
Spots titles Bazarr has had no subtitles for in days, and asks it to search again.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Bazarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Bazarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-subs/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-subs?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-saga"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-saga/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-saga">LomboSaga</a></h3>
Keeps book-series collections filled, from rules you write.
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
<a href="https://github.com/Lombo-Forge/lombo-gate"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-gate/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-gate">LomboGate</a></h3>
Approves small requests by itself, holds big ones for you, and pauses when space runs low.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Seerr%20%C2%B7%20Sonarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Seerr · Sonarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-gate/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-gate?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-nudge"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-nudge/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-nudge">LomboNudge</a></h3>
Finds approved requests that never arrived, says why, and retries them.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Seerr%20%C2%B7%20Sonarr%20%C2%B7%20Radarr-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Seerr · Sonarr · Radarr">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-nudge/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-nudge?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-farewell"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-farewell/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-farewell">LomboFarewell</a></h3>
A "Leaving soon" row in Jellyfin, and a way for viewers to keep a title longer.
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
<a href="https://github.com/Lombo-Forge/lombo-nap"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-nap/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-nap">LomboNap</a></h3>
Asks "Still watching?" and stops playback nobody is watching. Each person sets their own limit.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-nap/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-nap?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-visa"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-visa/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-visa">LomboVisa</a></h3>
Blocks new sign-ins from abroad, with travel windows for the trips you know about.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-visa/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-visa?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-invite"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-invite/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-invite">LomboInvite</a></h3>
Invite links where a friend picks a name, a PIN and a profile picture.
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
<a href="https://github.com/Lombo-Forge/lombo-wrapped"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-wrapped/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-wrapped">LomboWrapped</a></h3>
A monthly and yearly viewing summary, posted to Discord or any webhook.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20%C2%B7%20Playback%20Reporting-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin · Playback Reporting">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-wrapped/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-wrapped?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-hangup"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-hangup/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-hangup">LomboHangup</a></h3>
Frees Live TV tuners that Jellyfin keeps open after the viewer has gone.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20Live%20TV-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin Live TV">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-hangup/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-hangup?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-idle"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-idle/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-idle">LomboIdle</a></h3>
Finds accounts nobody has used for months, warns, and can disable them.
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
<a href="https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf"><img src="https://raw.githubusercontent.com/Lombo-Forge/jellyfin-plugin-lomboshelf/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf">LomboShelf</a></h3>
A streaming-style home screen and theme for Jellyfin's web client.
<br><br>
<img src="https://img.shields.io/badge/works%20with-Jellyfin%20plugin-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with Jellyfin plugin">
<br><br>
<a href="https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/jellyfin-plugin-lomboshelf?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-vault"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-vault/main/assets/icon-512.png" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-vault">LomboVault</a></h3>
Encrypted config backups, with a restore drill that proves they restore.
<br><br>
<img src="https://img.shields.io/badge/works%20with-any%20folders%20%C2%B7%20age-2b211b?style=for-the-badge&labelColor=4a3426" alt="Works with any folders · age">
<br><br>
<a href="https://github.com/Lombo-Forge/lombo-vault/releases/latest"><img src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-vault?style=for-the-badge&label=release&color=ff6a1a&labelColor=4a3426" alt="Latest release"></a>
<br><br>
</td>
<td align="center" valign="top" width="33%">
<br>
<a href="https://github.com/Lombo-Forge/lombo-jellyfin-template"><img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-jellyfin-template/main/assets/icon.svg" width="84" height="84" alt=""></a>
<h3><a href="https://github.com/Lombo-Forge/lombo-jellyfin-template">Template</a></h3>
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

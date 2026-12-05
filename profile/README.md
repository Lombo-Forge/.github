<p align="center"><img src="banner.png" alt="Lombo Forge: small, sharp tools for self-hosted media" width="100%"></p>

**Lombo Forge** makes small, open-source tools for people who run their own media server. Each tool does one job, works on its own, and comes with the files an AI coding agent needs to install it into *your* setup, not just ours.

Everything here is [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). None of it is affiliated with or endorsed by the Jellyfin project; "for Jellyfin" only says what it works with.

## The tools

The container and Python tools are **dry-run by default** and have a `doctor` command that checks your setup (LomboShelf is a Jellyfin plugin and has neither; LomboVault writes backups even in dry run, which only stops it deleting old ones). Each README says how far the tool has been tested. These are early releases: read that before you rely on one.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Tool | Release | Works with | Install as | What it does |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-tier/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboTier**](https://github.com/Lombo-Forge/lombo-tier) | 1.0.3 | Jellyfin, mergerfs | Docker container | Moves movies and seasons between SSD and HDD by what people watch. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-shrink/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboShrink**](https://github.com/Lombo-Forge/lombo-shrink) | 1.1.0 | ffmpeg and a graphics card; optional Jellyfin, Sonarr, Radarr | Python, on your PC | Re-encodes a library to H.265 on your PC's graphics card. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-nudge/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboNudge**](https://github.com/Lombo-Forge/lombo-nudge) | 1.0.0 | Seerr, Sonarr, Radarr | Docker container | Says why approved requests never arrived. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-gate/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboGate**](https://github.com/Lombo-Forge/lombo-gate) | 1.0.0 | Seerr, Sonarr | Docker container | Approves small requests; holds big TV ones; pauses when space is low. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-saga/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboSaga**](https://github.com/Lombo-Forge/lombo-saga) | 1.0.0 | Kavita | Docker container | Keeps Kavita book-series collections filled. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-hangup/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboHangup**](https://github.com/Lombo-Forge/lombo-hangup) | 1.0.0 | Jellyfin Live TV | Docker container | Frees stuck Live TV streams. Tried with a fake channel, not real TV apps. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-nap/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboNap**](https://github.com/Lombo-Forge/lombo-nap) | 1.0.1 | Jellyfin | Docker container | Asks "Still watching?" and stops unattended playback. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/jellyfin-plugin-lomboshelf/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboShelf**](https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf) | 0.3.0 | Jellyfin web client | Jellyfin plugin | Streaming-style home screen and theme for Jellyfin's web client. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-farewell/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboFarewell**](https://github.com/Lombo-Forge/lombo-farewell) | 1.0.0 | Jellyfin, Maintainerr | Docker container | A "Leaving soon" collection, with postponing. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-visa/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboVisa**](https://github.com/Lombo-Forge/lombo-visa) | 1.0.0 | Jellyfin; optional reverse proxy | Docker container | Blocks new sign-ins from abroad, with travel windows. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-vault/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboVault**](https://github.com/Lombo-Forge/lombo-vault) | 1.0.0 | any folders; age | Docker container | Encrypted config backups with a restore drill. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-wrapped/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboWrapped**](https://github.com/Lombo-Forge/lombo-wrapped) | 1.0.0 | Jellyfin + Playback Reporting plugin; Discord or any webhook | Docker container | A monthly and yearly viewing summary, posted to Discord or any webhook. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-genres/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboGenres**](https://github.com/Lombo-Forge/lombo-genres) | 1.0.0 | Jellyfin | Docker container | One collection per genre, so TV apps can browse by genre. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-audit/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboAudit**](https://github.com/Lombo-Forge/lombo-audit) | 1.0.0 | Jellyfin; optional Sonarr, Radarr, Playback Reporting plugin | Docker container | Weekly read-only audit: missing episodes, duplicates, no English, low bitrate, transcodes. Sonarr and Radarr checks tried against fakes only. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-idle/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboIdle**](https://github.com/Lombo-Forge/lombo-idle) | 0.1.0 | Jellyfin | Docker container | Finds accounts nobody has used for months, warns, and can disable them. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-subs/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboSubs**](https://github.com/Lombo-Forge/lombo-subs) | 1.0.0 | Bazarr | Docker container | Chases subtitles Bazarr has been missing for days. Tried without a subtitle provider. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-invite/main/assets/icon-512.png" width="40" height="40" alt=""> | [**LomboInvite**](https://github.com/Lombo-Forge/lombo-invite) | 0.1.0 | Jellyfin | Docker container | Invite links where a new user picks a name, a PIN and a picture. Reusable links, imported codes, your own look. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo-jellyfin-template/main/assets/icon.svg" width="40" height="40" alt=""> | [**lombo-jellyfin-template**](https://github.com/Lombo-Forge/lombo-jellyfin-template) | 1.1.2 | Jellyfin | Docker container | Starting point for your own small Jellyfin companion app: tested, containerised, renames itself in one command. |
| <img src="https://raw.githubusercontent.com/Lombo-Forge/lombo/main/brand/lombo-forge-460.png" width="40" height="40" alt=""> | [**lombo**](https://github.com/Lombo-Forge/lombo) | n/a | – | – | The hub: plugin repository manifest, brand assets, testing checklists and a one-page site. |

None of the tools has had an independent review.

Found something that does not match? A report of what you ran and what happened is the most useful contribution: open an issue in the tool's repo, and see `lombo/docs/testing-checklists.md` for what is still unproven.

## Make your own

Start from the [template](https://github.com/Lombo-Forge/lombo-jellyfin-template): click **Use this template**, run one script, replace one function. It is the same base the tools above are built from, with ruff, strict mypy, pre-commit, tests and CI already set up.

## Working with an AI coding agent

Each tool works from its README's quick start alone. To go further, every repo has an `AGENTS.md` and a `CLAUDE.md`, plus skills for installing the tool, troubleshooting it and changing it. Point your agent at the repo and ask it to set the tool up for your stack. To wire several tools into one server, with cards and buttons in your own dashboard, give your agent [the map](https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md).

## Contributing

Bug reports, ideas and pull requests are welcome in any repo. The rules are short: [CONTRIBUTING](https://github.com/Lombo-Forge/.github/blob/main/CONTRIBUTING.md), [security reports](https://github.com/Lombo-Forge/.github/blob/main/SECURITY.md) and the [code of conduct](https://github.com/Lombo-Forge/.github/blob/main/CODE_OF_CONDUCT.md).

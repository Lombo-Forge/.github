<p align="center"><img src="banner.png" alt="Lombo Forge: small, sharp tools for self-hosted media" width="100%"></p>

**Lombo Forge** makes small, open-source tools for people who run their own media server. Each tool does one job, works on its own, and comes with the files an AI coding agent needs to install it into *your* setup, not just ours.

Everything here is [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). None of it is affiliated with or endorsed by the Jellyfin project; "for Jellyfin" only says what it works with.

## The tools

The container and Python tools are **dry-run by default** and have a `doctor` command that checks your setup (LomboShelf is a Jellyfin plugin and has neither; LomboVault writes backups even in dry run, which only stops it deleting old ones). Each README says how far the tool has been tested. These are early releases: read that before you rely on one.

| Tool | Release | End-to-end tested | On my server | Install as | What it does |
|---|---|:---:|:---:|---|---|
| [**LomboTier**](https://github.com/Lombo-Forge/lombo-tier) | 1.0.1 | ✅ | ✅ | Docker container | Moves movies and seasons between SSD and HDD by what people watch. |
| [**LomboShrink**](https://github.com/Lombo-Forge/lombo-shrink) | 0.2.4 | ✅ | ✅ swaps only | Python, on your PC | Re-encodes a library to H.265 on your PC's graphics card. |
| [**LomboNudge**](https://github.com/Lombo-Forge/lombo-nudge) | 1.0.0 | ✅ | ✅ | Docker container | Says why approved requests never arrived. |
| [**LomboGate**](https://github.com/Lombo-Forge/lombo-gate) | 0.2.2 | ✅ | ✅ | Docker container | Approves small requests; holds big TV ones; pauses when space is low. |
| [**LomboSaga**](https://github.com/Lombo-Forge/lombo-saga) | 1.0.0 | ✅ | ✅ | Docker container | Keeps Kavita book-series collections filled. |
| [**LomboHangup**](https://github.com/Lombo-Forge/lombo-hangup) | 0.1.0 | ✅ | ✅ | Docker container | Frees stuck Live TV streams. Tried with a fake channel, not real TV apps. |
| [**LomboNap**](https://github.com/Lombo-Forge/lombo-nap) | 1.0.1 | ❌ | ✅ | Docker container | Asks "Still watching?" and stops unattended playback. |
| [**LomboShelf**](https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf) | 0.3.0 | ✅ | ❌ | Jellyfin plugin | Streaming-style home screen and theme for Jellyfin's web client. |
| [**LomboFarewell**](https://github.com/Lombo-Forge/lombo-farewell) | 0.3.3 | ✅ | ✅ | Docker container | A "Leaving soon" collection, with postponing. |
| [**LomboVisa**](https://github.com/Lombo-Forge/lombo-visa) | 1.0.0 | ✅ | ✅ | Docker container | Blocks new sign-ins from abroad, with travel windows. |
| [**LomboVault**](https://github.com/Lombo-Forge/lombo-vault) | 0.3.5 | ✅ | ✅ | Docker container | Encrypted config backups with a restore drill. |
| [**LomboWrapped**](https://github.com/Lombo-Forge/lombo-wrapped) | 0.1.0 | ✅ | ❌ | Docker container | A monthly and yearly viewing summary, posted to Discord or any webhook. Needs the Playback Reporting plugin. |
| [**LomboGenres**](https://github.com/Lombo-Forge/lombo-genres) | 0.1.0 | ✅ | ❌ | Docker container | One collection per genre, so TV apps can browse by genre. |
| [**LomboAudit**](https://github.com/Lombo-Forge/lombo-audit) | 0.1.0 | ✅ Jellyfin only | ❌ | Docker container | Weekly read-only audit: missing episodes, duplicates, no English, low bitrate, transcodes. Sonarr and Radarr checks tried against fakes only. |
| [**LomboIdle**](https://github.com/Lombo-Forge/lombo-idle) | 0.1.0 | ✅ | ❌ | Docker container | Finds accounts nobody has used for months, warns, and can disable them. |
| [**LomboSubs**](https://github.com/Lombo-Forge/lombo-subs) | 0.1.0 | ✅ | ❌ | Docker container | Chases subtitles Bazarr has been missing for days. Tried without a subtitle provider. |
| [**LomboInvite**](https://github.com/Lombo-Forge/lombo-invite) | 0.1.0 | ✅ | ❌ | Docker container | Invite links where a new user picks a name, a PIN and a picture. Reusable links, imported codes, your own look. |
| [**lombo-jellyfin-template**](https://github.com/Lombo-Forge/lombo-jellyfin-template) | 1.1.2 | – | – | Docker container | Starting point for your own small Jellyfin companion app: tested, containerised, renames itself in one command. |
| [**lombo**](https://github.com/Lombo-Forge/lombo) | n/a | – | – | – | The hub: plugin repository manifest, brand assets, testing checklists and a one-page site. |

**End-to-end tested:** the tool's main job has been run from start to finish against the real software it works with. **On my server:** it is doing that job on a live server today, not only watching in dry run. None of the tools has had an independent review.

LomboNap shows ❌ and ✅ because it is live on that server, but nobody has yet confirmed on a screen that a prompt and stop were obeyed.

Found something that does not match? A report of what you ran and what happened is the most useful contribution: open an issue in the tool's repo, and see `lombo/docs/testing-checklists.md` for what is still unproven.

## Make your own

Start from the [template](https://github.com/Lombo-Forge/lombo-jellyfin-template): click **Use this template**, run one script, replace one function. It is the same base the tools above are built from, with ruff, strict mypy, pre-commit, tests and CI already set up.

## Working with an AI coding agent

Every repo has an `AGENTS.md` and a `CLAUDE.md`, plus skills for installing the tool, troubleshooting it and changing it. Point your agent at the repo and ask it to set the tool up for your stack.

## Contributing

Bug reports, ideas and pull requests are welcome in any repo. The rules are short: [CONTRIBUTING](https://github.com/Lombo-Forge/.github/blob/main/CONTRIBUTING.md), [security reports](https://github.com/Lombo-Forge/.github/blob/main/SECURITY.md) and the [code of conduct](https://github.com/Lombo-Forge/.github/blob/main/CODE_OF_CONDUCT.md).

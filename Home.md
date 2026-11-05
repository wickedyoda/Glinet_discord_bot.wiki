# Discord Invite + Utility Bot Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/wickedyoda/Glinet_discord_bot/main/assets/images/glinet-bot-round.png" alt="GL.iNet Bot Logo (Round)" width="170" />
</p>

This wiki is the complete operations and feature reference for the `GL.iNet UnOfficial Discord Bot`.

## Platform Summary

Core capabilities:

- Role-bound invite links and 6-digit access code flows
- Bulk CSV role assignment with rich result reporting
- Tag auto-replies and dynamic slash command generation
- Source-specific search helpers for GL.iNet forums, OpenWrt forums, Reddit, and docs
- Utility commands for ping, uptime/status, URL shortening/expansion, and quick greeting/image helpers
- Country suffix nickname utilities
- Moderation tooling for members, roles, event logs, and moderator-only random member selection with a 7-day cooldown
- Firmware feed monitor with scheduled notification delivery
- Reddit feed monitor with channel-to-Discord posting for configured subreddits
- YouTube feed monitor with channel-to-Discord posting
- LinkedIn public profile monitor with channel-to-Discord posting
- Member activity analytics with private `/stats`, rolling 90-day retention, optional startup backfill, and ZIP export from the web GUI
- Guild-scoped welcome automation with optional channel message, optional DM, and optional uploaded image attachment with enforced size and dimension validation
- Secure web admin interface with per-command permissions, action history, observability, Reddit/YouTube/LinkedIn subscriptions, member activity views, and user management
- Dashboard command-status view showing the selected server's commands, effective access level, and enabled/disabled state
- Multi-guild admin model with optional managed-guild allowlist filtering
- Guild data archival for 14 days after the bot leaves a server, with automatic restore on same-ID rejoin during that window
- Three web-user roles:
  - `Admin`
  - `Read-only`
  - `Glinet-Read-Only` (primary-guild-only read access to GL.iNet community management pages)
  - `Glinet-RW` (primary-guild-only guild-scoped write access for the GL.iNet community)
- SQLite-backed persistence with legacy merge imports on startup

## Read by Goal

- I need full command list and access restrictions:
  - [Command Reference](Command-Reference)
- I need onboarding/access role setup:
  - [Join With an Invite Code](Join-With-Invite-Code) (member guide)
  - [Role Access and Invites](Role-Access-and-Invites) (admin guide)
- I need moderation/logging operations:
  - [Moderation and Logs](Moderation-and-Logs)
- I need web GUI administration details:
  - [Web Admin Interface](Web-Admin-Interface)
- I need deployment and proxy guidance:
  - [Docker and Portainer Deploy](Docker-and-Portainer-Deploy)
  - [Reverse Proxy Web GUI](Reverse-Proxy-Web-GUI)
- I need security baseline and controls:
  - [Security Hardening](Security-Hardening)
- I need variable documentation:
  - [Environment Variables](Environment-Variables)

## Feature Pages

- [Role Access and Invites](Role-Access-and-Invites)
- [Join With an Invite Code](Join-With-Invite-Code)
- [Bulk CSV Role Assignment](Bulk-CSV-Role-Assignment)
- [Tag Responses](Tag-Responses)
- [Search and Docs](Search-and-Docs)
- [Country Code Commands](Country-Code-Commands)
- [Moderation and Logs](Moderation-and-Logs)
- [Firmware Monitor](Firmware-Monitor)
- [Web Admin Interface](Web-Admin-Interface)

## Operations and Security Pages

- [Environment Variables](Environment-Variables)
- [Docker and Portainer Deploy](Docker-and-Portainer-Deploy)
- [Reverse Proxy Web GUI](Reverse-Proxy-Web-GUI)
- [Data Files](Data-Files)
- [Security Hardening](Security-Hardening)
- [Command Reference](Command-Reference)

## Source of Truth

- Main README: [`README.md`](https://github.com/wickedyoda/Glinet_discord_bot/blob/main/README.md)
- Bot implementation: [`bot.py`](https://github.com/wickedyoda/Glinet_discord_bot/blob/main/bot.py)
- Web admin implementation: [`web_admin.py`](https://github.com/wickedyoda/Glinet_discord_bot/blob/main/web_admin.py)

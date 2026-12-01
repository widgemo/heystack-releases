# What Heystack does not do (yet)

Heystack is in beta. This page is the honest list, so you can decide before you install. Items marked *planned* are on the
roadmap; the rest are choices.

## Deploying

- **It serves nothing itself.** Heystack pulls a branch into a folder on your machine, builds it and restarts the program you
  already run there (PM2 or systemd). Your app's port, proxy and domain are yours. Restarting Docker containers is not
  supported.
- **One checkout and one watched branch per repository.** There are no separate preview environments for every feature branch
  or pull request yet (*planned*). Today the box shows one version of a project: your `dev` branch.
- **Rollback puts the code back, not the database.** Migrations that already ran are not undone.
- **Runbooks run commands on your machine.** That is the point, and it is why access is limited: tokens for scripts and AI
  agents are *read only* or *read and deploy*, deploying with a token must be allowed per project, and force-resync, rollback
  and changing steps need full access.
- **Webhooks: GitHub and Bitbucket.** GitLab webhooks are not supported.

## Providers

- **Integrations are read only.** Heystack reads projects and deployments from Vercel, Netlify, Cloudflare Pages, Render,
  Railway and Fly.io; it does not create DNS records or tunnels for you (the guide shows how to set up a Cloudflare Tunnel by
  hand). Deployment history (and "what is live") needs Vercel today; the others list projects only.
- **The pull request comment and deploy status are GitHub only**, and need a token with *Pull requests: read and write*.

## Running it

- **A Docker install is the dashboard, not the deployer.** A container cannot see your project folders, so Git Sync
  deployments, Pipeline, port checks of your apps and the scanner need the installer. [DOCKER.md](DOCKER.md) has the table.
- **Watching backups needs the same machine, or a report.** Heystack only *watches* backups and jobs (it never runs or restores them). Looking at a folder, a status file or a command works for the installer; a Docker install cannot see the host, so a job there reports in itself with `curl` ([JOBS.md](JOBS.md)).
- **Host health is for the native install.** Inside a Docker container the disk, drives and temperature belong to the container, so the Host page says it is not available and collects nothing. Temperature and the power and throttling flags are read from the Raspberry Pi (and any machine that reports a CPU temperature); other machines simply do not show them.
- **Early warnings are rules with fixed kinds, and the kernel ones need the logs.** The alert rules (low memory, memory and I/O pressure, swap, a hung task, an out-of-memory kill, SD card errors, a flapping network link, the Cloudflare tunnel down) can be switched off and their limits changed, but you cannot add your own kind. The kernel ones need Heystack to read `/var/log/kern.log` and `/var/log/syslog`, or, on a host without those files, the systemd journal (the user Heystack runs as must be in the `systemd-journal` group). The log patterns themselves (hung task, SD card, disk I/O error, read-only remount, out of memory, memory pressure, thermal throttling, watchdog reset) can be switched off and given a severity, but you cannot add your own pattern. The "biggest processes by memory" in a memory alert is resident memory read once when the alert fires; it counts shared pages twice and only names the process, not what it was doing. There is no e-mail channel (ntfy and a signed webhook only), and a tunnel that keeps reconnecting or a failed external check is not watched.
- **Memory by program is a reading every 5 minutes, and a hint, not a diagnosis.** It groups processes by pm2 app, VS Code server, Claude Code and so on from what `/proc` shows (names only, never command lines), so a program it does not recognise is listed under its own name. Processes owned by another user (root, PostgreSQL, system services) cannot be looked into in detail, so their memory is an estimate (private pages of each process, plus the shared pages once per program) and the row says *estimated*; the total can be a few percent away from what the machine reports as used, and part of the machine's used memory (the kernel's own) belongs to no program. *Growing* needs about 8 readings and only says the memory mostly kept rising over the range, not why; *possibly left over* is a guess from a missing folder or a lost parent. Heystack never stops a program for you.
- **Host metrics over time are Linux only and best effort.** The sampler reads `/proc` and `/sys`; a machine or kernel without something (pressure information, zram, a CPU temperature) simply shows it as unavailable. Watchdog resets, kernel hung-task and SD card errors and out-of-memory kills come from `/var/log/kern.log` and `/var/log/syslog`, which Heystack can read only if its user may (on Ubuntu, the group `adm`); without that those events are not recorded, and the API says so. The history is 24 hours of 30-second samples and 30 days of 5-minute averages by default, and is lost with the database (the numbers are in the backups like everything else).
- **Process watch is for the native install and needs pm2.** The **Processes** page lists pm2 processes (and the systemd services your deployments restart, read only) and can restart, stop or empty the logs of a pm2 process. Inside Docker the processes belong to the container, so it is not available; without pm2 only the systemd services are looked at. It does not look at Docker containers, PM2 clusters on other machines, or processes started any other way.
- **"Safe to restart" only knows what Heystack knows.** It counts deployments (running or queued) and the job checks Heystack runs itself. It cannot see a backup, an upgrade or any program that runs on its own outside Heystack, and it never restarts the machine. The restart check after a boot needs the native install (it uses the machine's start time); the morning message also works in Docker, without the host lines.
- **PostgreSQL is required** (15 or newer). The installer can set it up on Debian, Ubuntu and Raspberry Pi OS; there is no
  SQLite option.
- **The installer is for Linux with systemd.** On macOS you start the package by hand; Windows is not supported.
- **One kind of user.** There are accounts and limited tokens, but no roles or teams. Cloudflare Access can control who may
  sign in.
- **Messages go to ntfy or a signed webhook.** There are no built-in e-mail, Slack or Discord channels yet (*planned*); a
  webhook plus a small bridge covers them.
- **AI questions use Anthropic (Claude)** with your own key. There is no OpenAI or local model option.

## About the software

- **Closed source.** Free to use, no redistribution (see [License](README.md#license)).
- **Beta.** It runs the author's own projects every day, but it has had few other users. Back up (the installer does it
  daily), read the release notes before updating, and tell us what breaks ([BETA.md](BETA.md)).

- **The Cloudflare tunnel check sees what one request and cloudflared's metrics show.** It needs cloudflared's metrics endpoint for connections and reconnects (see the README, *The Cloudflare tunnel*; Heystack never edits cloudflared's configuration), and an address behind Cloudflare Access only proves the tunnel if Access lets the path through (a bypass for `/health`) or the path is one where Heystack itself answers. An Access login page is reported as "not proven", not as up. It looks at one tunnel, on this machine or through one public address; it does not know other tunnels, other hostnames or Cloudflare's own outages.

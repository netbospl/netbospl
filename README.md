# H̸͓̔͝i̷̱͛, I’m Piotr Matela <img align="right" src="./assets/netbospl.svg" width="164" alt="">

**I’m looking for a fully remote IT support or service desk role.**  
United Kingdom · English & Polish · [Connect on LinkedIn](https://www.linkedin.com/in/piotr-matela-00b9ba129/)

I troubleshoot Windows and Linux PCs, networks and backups. I explain fixes in plain language and show people how to check that they worked.

## How I’d handle a support ticket

> “The backup finished, but I can’t find my f̶̫͛i̷̙͑l̴̥̾e̵̱̕ŝ̸̞ on the server.”

1. **Trace the copy.** Check the job log for the time and destination of the last backup.
2. **Check the share.** A folder can still exist locally when the network share is unmounted. My [Linux backup tool](https://github.com/netbospl/UsefullScripts/blob/3845c6fc8d8d8ed47421cf1a110dfd7bfab0e2a7/rsync-backup-tui.sh#L110-L127) checks for a mount point. I’d also confirm it points to the right server and share.
3. **Test recovery.** Restore a sample file to a separate folder and ask the user to open it and confirm it’s the version they need.

## Projects and contributions

- **[VMware ESXi](https://github.com/netbospl/esxi-server/blob/main/skills/incident-triage/SKILL.md)** — I wrote an incident triage guide covering impact, evidence and escalation, plus a [change plan](https://github.com/netbospl/esxi-server/blob/main/templates/change-plan.md) with verification and rollback steps.
- **[Cua on KDE Wayland](https://github.com/trycua/cua/pull/3336)** — The team merged my change to help Cua identify individual windows. In [follow-up tests](https://github.com/trycua/cua/pull/3507), switching windows while holding a key sent the key release to the second window in all 10 trials.

## Contributing

I welcome [guide improvements](https://github.com/netbospl/esxi-server/blob/main/CONTRIBUTING.md) and [backup bug reports](https://github.com/netbospl/UsefullScripts/issues). Include your OS version, what you expected and what happened. Please remove personal details and credentials from logs.

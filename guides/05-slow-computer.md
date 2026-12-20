# Computer running slowly

**Applies to:** Windows 10/11  **Average fix time:** 15 to 30 minutes  **Category:** Hardware / Performance

## Quick questions to ask the user
1. Is it slow all the time, or only with certain apps?
2. When did you last restart? *(Use "restart", not "shut down". Fast Startup means shut down doesn't fully reset Windows.)*
3. Is it slow on the internet only, or opening files and programs too?

## Fix steps
1. **Restart.** Check uptime in Task Manager → Performance → CPU. More than a week means restart first.
2. **Task Manager (Ctrl + Shift + Esc):** sort by CPU, Memory and Disk to find what's using resources. Close or uninstall the culprit.
3. **Startup apps:** Task Manager → Startup apps. Disable anything unnecessary.
4. **Disk space:** keep at least 15% free on C:. Run Disk Cleanup or Settings → System → Storage → Temporary files.
5. **Windows Update:** a pending update can slow the machine. Install updates and restart.
6. **Malware check:** run a full scan in Windows Security or the company antivirus.
7. **Hardware check:** under 8 GB RAM, or a mechanical hard drive rather than an SSD, is often the real cause. Note the specs on the ticket and recommend an upgrade or replacement.

## Escalate if
- Disk errors, SMART warnings or the laptop overheating and shutting down: hardware replacement
- Antivirus finds malware: disconnect from the network and follow the security incident process

## Resolution note template
> PC slow, uptime 23 days, 94% disk usage from Windows Update. Installed pending updates and restarted, cleared 18 GB of temp files. Performance back to normal.

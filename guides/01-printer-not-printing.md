# Printer not printing

**Applies to:** Windows 10/11, network printers  **Average fix time:** 5 to 15 minutes  **Category:** Hardware / Printing

## Symptoms
- Jobs sit in the queue with "Error" or "Printing" and nothing comes out
- "Printer offline" shown in Settings
- Only one user affected, or everyone on the floor

## Quick questions to ask the user
1. Is it just you, or are colleagues also unable to print? *(Everyone means a printer or server issue. One user means their PC.)*
2. Does the printer screen show an error (paper jam, toner, tray)?
3. Did this work yesterday? Anything changed (new laptop, moved desks, Windows update)?

## Fix steps
1. **Check the printer itself.** Paper loaded, no jam, toner not empty, no error on the display. Power cycle it if it shows an error.
2. **Check it's online.** Print a configuration page from the printer's menu and note its IP address. From the user's PC run `ping <printer IP>`. No reply means a network or cable problem.
3. **Clear the stuck queue.** Settings → Bluetooth & devices → Printers & scanners → select the printer → Open print queue → Cancel all.
4. **Restart the Print Spooler** if jobs won't clear (needs admin):
   ```powershell
   Stop-Service Spooler -Force
   Remove-Item C:\Windows\System32\spool\PRINTERS\* -Force
   Start-Service Spooler
   ```
5. **Check the default printer.** Make sure the user is printing to the right device, and turn off "Let Windows manage my default printer" if it keeps switching.
6. **Remove and re-add the printer** from the print server (`\\printserver`) or by IP address.
7. **Update or reinstall the driver** using the manufacturer's universal driver if the problem continues.

## Escalate if
- The whole floor can't print and the printer is online: check the print server (Level 2)
- Hardware fault codes, grinding noises or repeated jams: log a call with the printer vendor

## Resolution note template
> Print queue stuck on [printer]. Cleared queue and restarted Print Spooler. Test page printed successfully. User confirmed.

# Outlook not opening, not syncing or keeps asking for a password

**Applies to:** Microsoft 365, Outlook desktop on Windows  **Average fix time:** 10 to 30 minutes  **Category:** Software / Email

## Symptoms
- Outlook stuck on "Loading profile" or crashes on start
- Emails not arriving, "Disconnected" or "Trying to connect" in the status bar
- Repeated password prompts

## Quick questions to ask the user
1. Does Outlook on the web (outlook.office.com) work? *(If yes, the mailbox is fine and the problem is the desktop app.)*
2. When did it start? After an update or a password change?
3. Is it affecting email, the calendar or both?

## Fix steps
1. **Check the service.** Look at Service health in the Microsoft 365 admin centre for any Exchange Online incidents.
2. **Test Outlook on the web.** If it fails there too, check the user's licence and mailbox in the admin centre.
3. **Start in safe mode:** press Win + R and run `outlook.exe /safe`. If it opens, disable add-ins under File → Options → Add-ins.
4. **Password prompts:** open Credential Manager → Windows Credentials and remove saved entries for Microsoft Office and Outlook, then sign in again.
5. **Repair Office:** Settings → Apps → Microsoft 365 → Modify → Quick Repair (then Online Repair if needed).
6. **Create a new Outlook profile:** Control Panel → Mail → Show Profiles → Add. Set it as the default. This fixes most corrupted profiles. The mailbox is stored in the cloud so no email is lost.
7. **Large mailbox:** check the mailbox isn't full (Mailbox settings in the admin centre) and help the user archive old mail.

## Escalate if
- Mailbox missing or licence issues you can't change: Level 2 / M365 admin
- Suspected compromised account (unexpected rules, sent items the user didn't send): escalate to security **immediately**

## Resolution note template
> Outlook stuck on loading profile. OWA working. Created new Outlook profile and set it as default. Mail and calendar synced, user confirmed.

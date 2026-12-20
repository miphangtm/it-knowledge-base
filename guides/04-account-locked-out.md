# Account locked out or password reset

**Applies to:** Active Directory / Microsoft Entra ID accounts  **Average fix time:** 5 minutes  **Category:** Access

## Before you do anything: verify identity
Never reset a password just because someone asks. Confirm who the caller is using your organisation's process, for example:
- Call back on the phone number listed in the staff directory, or
- Ask the user to confirm details only they would know (employee ID, manager's name), or
- Get confirmation from their manager

## Fix steps
1. **Check the account** in Active Directory Users and Computers (or with PowerShell):
   ```powershell
   Get-ADUser jsmith -Properties LockedOut, Enabled, PasswordLastSet, PasswordExpired
   ```
2. **Locked, password known:** unlock only. `Unlock-ADAccount jsmith`
3. **Password forgotten:** reset it to a temporary password and tick "User must change password at next logon". (See [`Reset-ADUserPassword.ps1`](https://github.com/miphangtm/it-admin-powershell-toolkit/blob/main/scripts/Reset-ADUserPassword.ps1) for a scripted version.)
4. **Give the temporary password by phone or in person**, never by email or chat.
5. **Keeps locking out?** An old password is saved somewhere. Check the user's phone email app, mapped drives, saved Wi-Fi and Credential Manager. On the domain controller, event ID **4740** shows which device caused the lockout.
6. **Account disabled:** don't re-enable without approval from the user's manager. Disabled usually means the person has left or is on extended leave.

## Escalate if
- Many accounts locking out at once (possible password-spraying attack): security team
- Admin or privileged accounts: follow the privileged access process

## Resolution note template
> User locked out after password change. Identity verified by callback. Unlocked account and removed old saved credentials from phone mail app. No further lockouts.

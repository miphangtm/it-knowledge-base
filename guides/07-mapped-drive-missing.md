# Shared drive missing or "Access denied"

**Applies to:** Mapped network drives and SharePoint libraries  **Average fix time:** 5 to 15 minutes  **Category:** Access

## Fix steps
1. **Check the connection:** is the user on the office network or the VPN? Drives won't map without one.
2. **Reconnect the drive:** File Explorer → This PC → Map network drive, using the path from your documentation (for example `\\fileserver\Finance`). Or from Command Prompt:
   ```cmd
   net use F: \\fileserver\Finance /persistent:yes
   ```
3. **Run Group Policy update** if drives are mapped by policy: `gpupdate /force`, then sign out and back in.
4. **Access denied:** check the user's group memberships:
   ```powershell
   Get-ADPrincipalGroupMembership jsmith | Select-Object Name
   ```
   Access is granted through groups, not individuals. **Do not add access without approval** from the data owner or manager. Log the approval on the ticket.
5. **Recently added to a group?** The user must sign out and back in to receive the new membership.

## Escalate if
- The server itself is unreachable for everyone: Level 2 / Infrastructure
- Files appear to be missing or renamed in bulk (possible ransomware): security team **immediately**

## Resolution note template
> F: drive missing after VPN reconnect. Remapped \\fileserver\Finance and ran gpupdate. User has access again.

# VPN won't connect

**Applies to:** Remote staff on Windows laptops  **Average fix time:** 10 to 20 minutes  **Category:** Network / Remote access

## Symptoms
- VPN client shows "Connection failed", "Authentication failed" or times out
- Connects, but internal sites and network drives don't open

## Quick questions to ask the user
1. Are you connected to the internet? Can you open a public website?
2. What is the exact error message? *(Ask for a screenshot.)*
3. Where are you working from? Hotel, café and some home routers block VPN traffic.
4. Have you changed your password recently?

## Fix steps
1. **Confirm internet access.** If there's no internet, troubleshoot the home Wi-Fi first or try a phone hotspot.
2. **Authentication errors:** check the account in Active Directory isn't locked out or expired, and that the password was recently changed. Confirm MFA prompts are being approved on the user's phone.
3. **Restart the client.** Fully quit the VPN app from the system tray and open it again. Restart the laptop if needed.
4. **Check the date and time.** An incorrect clock breaks certificate checks. Settings → Time & language → Set time automatically.
5. **Try a different network.** A phone hotspot quickly tells you whether the user's network is blocking VPN ports.
6. **Connected but no internal access:** run `ipconfig /all` and check that a VPN adapter has an IP address. Run `nslookup intranet.company.local` to test DNS. Try `ipconfig /flushdns`.
7. **Reinstall the VPN client** from the company portal if the profile appears corrupted.

## Escalate if
- Several remote users report the same issue at once (possible VPN gateway outage): Level 2 / Network team
- Certificate errors that persist after fixing the date and time

## Resolution note template
> VPN failing with authentication error. AD account was locked after a password change. Unlocked the account, user reconnected and confirmed access to network drives.

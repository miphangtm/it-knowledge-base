# No internet or Wi-Fi not connecting

**Applies to:** Windows laptops and desktops in the office  **Average fix time:** 5 to 20 minutes  **Category:** Network

## Quick questions to ask the user
1. Wired or Wi-Fi?
2. Is anyone near you having the same problem?
3. Can you see the company Wi-Fi network in the list?

## Fix steps
1. **One user or many?** Many users points to a network outage: escalate quickly.
2. **Basics:** check the network cable is plugged in at both ends, Wi-Fi is turned on and Flight mode is off.
3. **Check the IP address:** run `ipconfig`. An address starting with **169.254** means the PC couldn't get one from DHCP.
4. **Renew the address:**
   ```cmd
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```
5. **Test step by step:**
   - `ping 127.0.0.1`: the network adapter works
   - `ping <default gateway>`: the PC can reach the local network
   - `ping 8.8.8.8`: the internet is reachable
   - `nslookup google.com`: DNS works *(If ping 8.8.8.8 works but this fails, it's a DNS problem.)*
6. **Wi-Fi:** forget the network and reconnect. Check the password hasn't changed.
7. **Network reset:** Settings → Network & internet → Advanced network settings → Network reset (restarts the PC).
8. **Update the network adapter driver** from Device Manager or the manufacturer's site.

## Escalate if
- Multiple users affected, or the gateway can't be pinged: Network team
- The wall port appears dead (try another port or cable first)

## Resolution note template
> User had 169.254 address on Wi-Fi. Released and renewed IP, got valid DHCP address. Internet and network drives working.

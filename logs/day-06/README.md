# Day 06: Laptop Remote Admin, the .local Trap, and a Hung Remote Desktop Service

> **Date:** 2026-12-05
> 
> **Goal:** Put the Ubuntu laptop on the lab network as a remote admin station (NJG-0007), and design the travel router change (CHG-0003).
> 
> **Result:** ✅ NJG-0007 closed: the laptop has a wired lab connection, a DHCP reservation, working `nicea.local` lookups, and Remote Desktop to Decarabia. Along the way I fixed a Linux `.local` lookup problem, cleared a hung Remote Desktop service on the DC, and restored the lab's internet path. 🔄 CHG-0003 (travel router) is designed but not yet decided.

---

## Table of Contents

1. [Lab Snapshot](#1-lab-snapshot)
2. [GitHub Repo Rename](#2-github-repo-rename)
3. [CHG-0003: Travel Router Design](#3-chg-0003-travel-router-design)
4. [Making a Patch Cable for the Laptop](#4-making-a-patch-cable-for-the-laptop)
5. [NJG-0007: Laptop on the Lab Network](#5-njg-0007-laptop-on-the-lab-network)
6. [NJG-0007: Remote Desktop Hangs from Remmina](#6-njg-0007-remote-desktop-hangs-from-remmina)
7. [Decarabia's Hung Remote Desktop Service](#7-decarabias-hung-remote-desktop-service)
8. [Lost Internet After the Reboot](#8-lost-internet-after-the-reboot)
9. [Kerberos vs. Password Sign-In from Linux](#9-kerberos-vs-password-sign-in-from-linux)
10. [Closing NJG-0007: DHCP Reservation](#10-closing-njg-0007-dhcp-reservation)
11. [What I'd Do Differently](#11-what-id-do-differently)
12. [Result](#12-result)
13. [Follow-ups](#13-follow-ups)
14. [Skills Practiced and Cert Mapping](#14-skills-practiced-and-cert-mapping)

---

<p align="center">
  <img src="images/senior_technician.jpg" alt="Senior technician" width="500">
</p>

## 1. Lab Snapshot

Starting state, carried over from Day 05:

| Machine | Role | Address |
|---|---|---|
| **Decarabia** | Windows Server 2019 DC for `nicea.local`: AD DS, DNS, DHCP, NAT (RRAS, USB Wi-Fi = public side), TFTP | **192.168.0.10** |
| **Pixie** | Windows 11 Pro, domain client, no internet on purpose (dead-end gateway) | 192.168.0.101 |
| **Mothman** | Debian 13, headless | 192.168.0.104 |
| **X13 Yoga laptop** | Ubuntu, no built-in Ethernet jack | New today |

The domain lockout threshold is **5** (set in NJG-0005), and it applies to the admin account too, so every failed RDP attempt today was checked against the admin's `BadLogonCount` before retrying.

---

## 2. GitHub Repo Rename

The repo was renamed to **`nicea-homelab`** so it matches the domain's spelling (N-I-C-E-A). The local remote URL was updated. GitHub redirects the old URL, but links in the READMEs still need updating so they don't depend on the redirect.

> 📝 Still to do: update links that use the old name, fix `nicaea.local` typos in the Day 01 and Day 02 logs, and update the main README.

---

## 3. CHG-0003: Travel Router Design

**Request:** Use the TP-Link Roam 6 (TL-WR1512X) to connect the lab to the house Wi-Fi and add a firewall between the two networks.

Design only today. Nothing was plugged in.

| Setting | Value | Why |
|---|---|---|
| Mode | **Hotspot** (TP-Link's name for WISP) | Joins an existing Wi-Fi and creates a private network behind it. Client mode only bridges, so it adds no firewall. |
| Default LAN IP | Check the label (often 192.168.0.1 on TP-Link gear) | ⚠️ 192.168.0.1 is Pixie's dead-end gateway. If the router joined the lab at .1 with DHCP on, Pixie would get internet and the lab would have a second DHCP server. |
| First steps | Firmware update, new admin password, change LAN IP and DHCP | All done with the router **disconnected** from the lab |

**Options:**

| Option | Path | What changes on Decarabia |
|:-:|---|---|
| A | House Wi-Fi → Roam 6 → Decarabia's USB Wi-Fi → RRAS NAT → lab | Wi-Fi joins the Roam 6 instead of the house. Smallest change. DC stays on two networks. |
| B | Like A, but cabled to a second USB Ethernet port on Decarabia | Wired upstream. Needs another adapter. DC stays on two networks. |
| C | House Wi-Fi → Roam 6 → Cerberus → Pascal → lab | NAT moves off the DC and the Wi-Fi adapter comes out. The Roam 6 becomes the lab gateway at an unused address, with its DHCP off. Removes the root cause of NJG-0006. |

**Status:** ⏸️ On hold. Option and naming decision still open.

> 🧠 **Lesson:** Check a new device's default IP and DHCP settings before it touches the network. A factory-default router can quietly undo a security control, like Pixie's dead-end gateway.

---

## 4. Making a Patch Cable for the Laptop

The new USB-C Ethernet adapter arrived, so I made a ~3 ft patch cable for it with pass-through RJ45 plugs.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Stripped the jacket | ~2.5 in of exposed pairs | More than needed. 1.5 to 2 in is plenty. |
| 2 | Wiring standard | **T568A** on both ends | Straight-through (patch) cable. Both ends must match. |
| 3 | First crimp | ❌ Brown pair not cut flush at the tip | The pass-through blade missed wires that weren't straight and fully through |
| 4 | Re-terminated | ✅ Working | 💡 The wires hadn't been pushed far enough into the plug |
| 5 | Second, longer cable | ✅ | So the laptop and the rack panel could be used together |

> 🧠 **Lesson:** With pass-through plugs, every wire has to come straight out the front before crimping, or the blade can't reach it.

<table>
  <tr>
    <td><img src="images/network_crimp_01.jpg" alt="Network cable crimping, step 1" width="200"></td>
    <td><img src="images/network_crimp_02.jpg" alt="Network cable crimping, step 2" width="200"></td>
    <td><img src="images/network_crimp_03.jpg" alt="Network cable crimping, step 3" width="200"></td>
    <td><img src="images/network_crimp_04.jpg" alt="Network cable crimping, step 4" width="200"></td>
  </tr>
</table>

---

## 5. NJG-0007: Laptop on the Lab Network

**Request:** Set up the Ubuntu laptop as a remote admin station so Decarabia can be managed without the 1280x400 rack panel.

**Acceptance criteria:**
1. The laptop gets a lab address from Decarabia's DHCP.
2. The laptop resolves `nicea.local` and Decarabia by name.
3. The laptop opens a Remote Desktop session to Decarabia.
4. Decide on a DHCP reservation and internet access.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Plugged in the adapter | Ubuntu showed *Wired connection* with a **?** | Link up. The **?** only means Ubuntu's internet check failed. |
| 2 | `ip addr` | ✅ USB adapter UP at **192.168.0.105/24**, dynamic | Lease of about 8 days, which is Windows DHCP's default, so it came from Decarabia |
| 3 | Wi-Fi interface | DOWN | The laptop is only on the lab network |
| 4 | `ip route` | ✅ Default gateway **192.168.0.10** | Unlike Pixie, the laptop gets a real gateway |
| 5 | `resolvectl status` | ✅ DNS server **192.168.0.10** | DHCP handed out the right DNS server |
| 6 | `ping -c 4 192.168.0.10` | ✅ Replies in under 2 ms | Path to Decarabia works |
| 7 | `ping -c 4 nicea.local` | ❌ *Name or service not known* | Name lookups failing, not the network |
| 8 | `nslookup nicea.local 192.168.0.10` | ✅ Returns only 192.168.0.10 | Decarabia's DNS works, and the NJG-0006 workaround is still holding |
| 9 | `grep hosts /etc/nsswitch.conf` | `files mdns4_minimal [NOTFOUND=return] dns` | 💡 **Root cause:** Ubuntu sends every `.local` name to multicast DNS first, and `[NOTFOUND=return]` stops the lookup before it reaches real DNS |
| 10 | Edited the line with `nano` to put `dns` before mDNS | ✅ Saved | A `sed` one-liner failed when retyped by hand, so I edited the file directly |
| 11 | `ping -c 4 nicea.local` | ✅ Replies in about 2 ms | Name resolution fixed |

```bash
grep hosts /etc/nsswitch.conf
sudo cp /etc/nsswitch.conf /etc/nsswitch.conf.bak
sudo nano /etc/nsswitch.conf
# hosts: files dns mdns4_minimal [NOTFOUND=return]
```

> 📝 `.local` is reserved for multicast DNS (RFC 6762), which is why Linux and macOS treat it specially. A production AD domain would use a registered name or a subdomain of one. Mothman will probably need the same fix before it joins the domain.

> 🧠 **Lesson:** When DNS works with `nslookup` but not with `ping`, the problem is in the client's lookup order, not on the DNS server. `nslookup` asks DNS directly, and `ping` goes through `nsswitch.conf`.

---

## 6. NJG-0007: Remote Desktop Hangs from Remmina

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Remmina, RDP to `decarabia.nicea.local` | Stuck at *Connecting*, no error | |
| 2 | `nc -zv decarabia.nicea.local 3389` | ✅ *succeeded* | The network and the RDP port are fine |
| 3 | Saved profile (group **Lab**), colour depth 16 bpp | Still stuck | |
| 4 | Ran Remmina from a terminal with debug logging | No new lines on connect | 💡 An older Remmina was still running and took the request. `pkill remmina` fixed that. |
| 5 | Debug output | ⚠️ *self-signed certificate*, CN matches the server | Expected for Remote Desktop's default certificate |
| 6 | Next errors | ❌ *cannot find KDC for realm NICEA*, *NLA failed* | The laptop is trying Kerberos with the short domain name |
| 7 | Username in `user@nicea.local` form | ❌ `ERRCONNECT_ACTIVATION_TIMEOUT` | A different error: sign-in got further, then the session never finished starting |
| 8 | Checked the admin account on Decarabia | ✅ BadLogonCount **0**, not locked out | No lockout risk from the attempts so far |
| 9 | Colour depth back to Automatic | ❌ Same timeout | Not a display setting |
| 10 | Remote Desktop from **Pixie** | ❌ Black screen, then *session has ended* | 💡 Fails from Windows too, so the problem is on **Decarabia** |

```bash
nc -zv decarabia.nicea.local 3389
pkill remmina
G_MESSAGES_DEBUG=remmina remmina
```

> 🧠 **Lesson:** Testing from a second client split the problem in half. Once Pixie failed the same way, I stopped changing laptop settings and looked at the server.

---

## 7. Decarabia's Hung Remote Desktop Service

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Signing in at Decarabia's console | *Remote Desktop Services is currently busy* | The service itself was in trouble |
| 2 | `qwinsta` | Console session Active, one `rdp-tcp` session stuck in **Conn**, listener in Listen | A half-open session from the failed attempts |
| 3 | `rwinsta <ID>` on the stuck session only | ✅ Gone from `qwinsta` | Left the listener alone, since it accepts new connections |
| 4 | Retried from Pixie | ❌ Black screen again | |
| 5 | `Restart-Service TermService -Force` | Stuck at *waiting for service to stop* | |
| 6 | `sc.exe queryex TermService` | State **STOP_PENDING**, with its PID | The service was hung while stopping |
| 7 | `tasklist /svc /fi "PID eq <PID>"` | Only **TermService** in that `svchost.exe` | 💡 Safe to end without taking down anything else |
| 8 | `taskkill /PID <PID> /F` | ❌ *Access is denied*, then ✅ from an **elevated** PowerShell | |
| 9 | `Start-Service TermService`, `Get-Service TermService` | ✅ Running | |
| 10 | Retried from Pixie | ❌ Error **0x10b** | A generic "server ended the session" code |
| 11 | LocalSessionManager log | Event 25 (reconnect), event 40 with reason codes **5** and **0** | Normal handoff events; they didn't show the cause |
| 12 | Signed out of the console so RDP would start a fresh session | ❌ Still failed after *verified by using Kerberos* | Not tied to the old session |
| 13 | **Restarted Decarabia from Windows** | Took well over 5 minutes to shut down, then booted | A slow shutdown is common for a DC after a hung service |
| 14 | Remote Desktop from Pixie | ✅ Desktop | The reboot cleared it |

```powershell
qwinsta
rwinsta <session-id>
sc.exe queryex TermService
tasklist /svc /fi "PID eq <pid>"
taskkill /PID <pid> /F
Start-Service TermService
Get-Service TermService
Get-WinEvent -LogName "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational" -MaxEvents 10 | Format-List TimeCreated, Id, Message
```

> ⚠️ The exact cause of the hang wasn't found. Decarabia has had two hard power-offs recently (Day 04 and the light-switch outage), so its event logs and `dcdiag` are worth another look.

> 🧠 **Lesson:** Before ending a service's process, check what else shares it. `tasklist /svc` showed TermService was alone in its `svchost.exe`, so ending it couldn't take down AD, DNS, or DHCP. When targeted fixes keep failing, a clean restart is a legitimate next step, not a defeat.

---

## 8. Lost Internet After the Reboot

To test the laptop's RDP client, I needed to install the command-line FreeRDP client, and `apt` couldn't reach the internet.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | `sudo apt install freerdp3-x11` | A list of **Ign** lines, nothing downloaded | No internet from the laptop |
| 2 | Laptop: `ping -c 4 8.8.8.8` | ❌ No replies | |
| 3 | Decarabia: `ping 8.8.8.8` | ❌ *Transmit failed* | 💡 Decarabia had no way out, so the problem was its upstream Wi-Fi, not the laptop. Third time for this adapter (Days 03 and 05). |
| 4 | Tried a new Ugreen USB Wi-Fi adapter | It showed up as a small drive holding an AIC Semiconductor driver installer | Common for cheap Wi-Fi adapters. Not finished today. |
| 5 | Windows troubleshooter offered to *enable DHCP on Ethernet* | ❌ Declined | ⚠️ Decarabia's Ethernet is static at 192.168.0.10 on purpose. Enabling DHCP would break DNS, DHCP, and the domain for the whole lab. |
| 6 | Restored the upstream connection | ✅ Decarabia and the laptop back online | |
| 7 | `sudo apt install freerdp3-x11` | ✅ Installed | |

> 🧠 **Lesson:** Don't accept every automatic repair. A troubleshooter only sees one machine, and on a server with a static IP its "fix" would have taken down the whole lab.

---

## 9. Kerberos vs. Password Sign-In from Linux

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Remmina with the domain as `NICEA.LOCAL` | ❌ Activation timeout | |
| 2 | `qwinsta` on Decarabia | Only the listener | Nothing stuck this time |
| 3 | `xfreerdp3` by **name** | ❌ *Server not found in Kerberos database* | FreeRDP fails the same way, so it's not a Remmina bug |
| 4 | `xfreerdp3` by **IP** (`/v:192.168.0.10`) | ✅ Desktop, after trusting the self-signed certificate | 💡 Connecting by IP makes the client skip Kerberos and use password-based (NTLM) sign-in |
| 5 | Remmina profile server changed to **192.168.0.10** | ✅ Desktop | |

```bash
xfreerdp3 /v:decarabia.nicea.local /u:<admin> /d:NICEA.LOCAL   # fails: Kerberos
xfreerdp3 /v:192.168.0.10 /u:<admin> /d:NICEA                  # works: NTLM
```

> ⚠️ **Documented deviation (lab only):** The laptop connects by IP and signs in with NTLM, because it isn't domain-joined and Kerberos from Ubuntu fails. **This is not something I would do normally.** NTLM is weaker than Kerberos. In production, I would configure Kerberos on the client (`krb5.conf`), or join it to the domain, and connect by name.

> 🧠 **Lesson:** Kerberos is tied to names, not addresses. From a Windows domain member it just works. From a non-joined Linux client, it needs its own setup.

---

## 10. Closing NJG-0007: DHCP Reservation

**Decisions:** The laptop gets a DHCP reservation, and it **keeps** internet access through Decarabia's NAT, unlike Pixie.

```powershell
Get-DhcpServerv4Lease -IPAddress 192.168.0.105 | Add-DhcpServerv4Reservation
Get-DhcpServerv4Reservation -ScopeId 192.168.0.0 | Format-List IPAddress, Name
```

| # | Check | Result |
|:-:|---|---|
| 1 | Laptop reservation | ✅ **192.168.0.105** |
| 2 | Pixie reservation | ✅ 192.168.0.101 (unchanged) |
| 3 | Mothman reservation | ✅ **192.168.0.104**, already in place. It wasn't in earlier notes, so I checked off that stretch goal. |

| # | Criterion | Result |
|:-:|---|---|
| 1 | Lab address from Decarabia's DHCP | ✅ |
| 2 | Resolves `nicea.local` by name | ✅ After the `nsswitch.conf` fix |
| 3 | Remote Desktop to Decarabia | ✅ By IP (see the deviation in section 9) |
| 4 | Reservation and internet decision | ✅ Reserved at .105, internet allowed |

**Result:** ✅ NJG-0007 closed.

<table>
  <tr>
    <td><img src="images/remote_desktop_success.jpg" alt="Remote Desktop session to Decarabia connected" width="400"></td>
    <td><img src="images/remote_laptop.jpg" alt="Ubuntu laptop used as the remote admin station" width="400"></td>
  </tr>
</table>

---

## 11. What I'd Do Differently

- **Test from a second client sooner.** I spent a long time changing Remmina settings before learning that Pixie failed too.
- **Check the server's sessions early.** `qwinsta` would have shown the stuck session right away.
- **Check the gateway host first when a client can't get out.** Decarabia's Wi-Fi adapter caused the internet outage for the third time.
- **Keep a known-good setup on hand.** A spare Wi-Fi adapter with its driver already on Decarabia would have saved time.

---

## 12. Result

- ✅ NJG-0007 closed: the laptop has a reservation at 192.168.0.105, internet access, name resolution, and Remote Desktop to Decarabia.
- ✅ Fixed Ubuntu's `.local` lookup order so it reaches the domain's DNS.
- ✅ Cleared a hung Remote Desktop service on Decarabia, using targeted steps first and then a clean restart.
- ✅ Restored Decarabia's upstream internet connection.
- ✅ Found that the laptop's Kerberos sign-in fails; it connects by IP (NTLM) for now.
- ✅ Two working patch cables (T568A).
- ✅ Repo renamed to `nicea-homelab`.
- 🔄 CHG-0003 (travel router): three options designed, decision pending.

---

## 13. Follow-ups

- [ ] CHG-0003: pick an option, settle the Cerberus naming, read the Roam 6's default IP from its label
- [ ] Get Kerberos working from the laptop (`krb5.conf` or a domain join) and connect by name
- [ ] Finish the Ugreen Wi-Fi adapter: driver, NAT public interface, and untick DNS registration (NJG-0006)
- [ ] Confirm which Wi-Fi adapter RRAS NAT is using now
- [ ] Re-run `dcdiag /q` and review System and TerminalServices logs from today
- [ ] Label or strap Decarabia's Wi-Fi adapter
- [ ] Mothman: check `/etc/nsswitch.conf` before a domain join
- [ ] Nanjo Group org chart and AD plan (moved to Day 07)
- [ ] NJG-0006 permanent fix (may be replaced by CHG-0003 Option C)
- [ ] GitHub: update old repo links, fix `nicaea.local` in Day 01 and 02, update the main README

---

## 14. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Terminating and testing T568A patch cables | ✅ | ✅ | |
| Linux network checks: `ip addr`, `ip route`, `resolvectl` | ✅ | ✅ | |
| DNS lookup order (`nsswitch.conf`, mDNS vs. DNS) | ✅ | ✅ | |
| Port testing with `nc` | | ✅ | ✅ |
| Reading client debug logs and error codes | ✅ | ✅ | |
| Remote Desktop sessions: `qwinsta`, `rwinsta` | ✅ | | |
| Ending a hung service safely (`sc queryex`, `tasklist /svc`, `taskkill`) | ✅ | | |
| Windows event logs for Remote Desktop | ✅ | | ✅ |
| Kerberos vs. NTLM authentication | | | ✅ |
| Self-signed certificates and trust prompts | | | ✅ |
| Declining an unsafe automatic repair on a server | ✅ | ✅ | |
| DHCP reservations | ✅ | ✅ | |
| Travel router design: WISP, double NAT, rogue DHCP risk | | ✅ | ✅ |

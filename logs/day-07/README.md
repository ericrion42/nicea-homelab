# Day 07: Backup Prep, a Rebuilt NAS, and Hourly Health Reports

> **Date:** 2026-12-06
> 
> **Goal:** Start a backup, disaster recovery, scripting, and capacity-monitoring track modeled on a Systems Engineer I posting: get the NAS ready as a backup target and put health reporting in place on Windows and Linux.
> 
> **Result:** ✅ Hourly health reports now run on Decarabia (PowerShell + Task Scheduler) and Mothman (Bash + cron). The domain controller's clock was found on the wrong time zone with no time source and fixed. The NAS was brought onto the lab network, found to have no usable storage pool, factory-reset, and is rebuilding its RAID 5. 🔄 The first backup is still waiting on the NAS share.

---

## Table of Contents

1. [Lab Snapshot](#1-lab-snapshot)
2. [Why the Plan Changed](#2-why-the-plan-changed)
3. [DSRM Password Reset](#3-dsrm-password-reset)
4. [Lab Access Policy: Five Password Tiers](#4-lab-access-policy-five-password-tiers)
5. [NJG-0008: Bringing the NAS onto the Lab Network](#5-njg-0008-bringing-the-nas-onto-the-lab-network)
6. [NJG-0008: Regaining Admin Access](#6-njg-0008-regaining-admin-access)
7. [The Domain Controller's Clock](#7-the-domain-controllers-clock)
8. [NJG-0008: A Storage Pool That Was Never Built](#8-njg-0008-a-storage-pool-that-was-never-built)
9. [NJG-0010: PowerShell Health Report](#9-njg-0010-powershell-health-report)
10. [NJG-0010: Scheduled Task Fails with Exit Code 1](#10-njg-0010-scheduled-task-fails-with-exit-code-1)
11. [NJG-0010: Bash Health Report on Mothman](#11-njg-0010-bash-health-report-on-mothman)
12. [NJG-0009 Prep: Windows Server Backup](#12-njg-0009-prep-windows-server-backup)
13. [Planned: Renaming the Domain to Amala](#13-planned-renaming-the-domain-to-amala)
14. [What I'd Do Differently](#14-what-id-do-differently)
15. [Result](#15-result)
16. [Follow-ups](#16-follow-ups)
17. [Skills Practiced and Cert Mapping](#17-skills-practiced-and-cert-mapping)

---

## 1. Lab Snapshot

| Machine | Role | Address |
|---|---|---|
| **Decarabia** | Windows Server 2019 DC for `nicea.local`: AD DS, DNS, DHCP, NAT, TFTP | 192.168.0.10 |
| **Pixie** | Windows 11 Pro domain client, no internet on purpose | 192.168.0.101 |
| **Mothman** | Debian 13, headless | 192.168.0.104 |
| **Laptop** | Ubuntu remote admin station (battery dead today, so I worked from the rack's touch panel) | 192.168.0.105 |
| **tartarus** | Lenovo ix4-300d NAS, new to the lab network today | 192.168.0.106 |

Checking real values today corrected three entries in my own inventory:

| Item | Inventory said | Actual |
|---|---|---|
| NAS drives | 4 × 500 GB | **4 × 250 GB** (WD2500AAKS) |
| Decarabia's disk | 256 GB SSD | **~1 TB** (930.9 GB in Windows) |
| Decarabia's time zone | Eastern | **Pacific** (fixed, see section 7) |

---

## 2. Why the Plan Changed

The original Day 07 queue (P330 memory upgrade, Jack Frost's role, travel router) was put on hold for a new priority: backup and recovery, disaster recovery testing, PowerShell scripting, and capacity monitoring. I broke it into tickets small enough to finish in short sessions, each handled like a change request (plan, test, document):

| # | Ticket | Status |
|:-:|---|:-:|
| 1 | NJG-0008: NAS as a backup target | 🔄 |
| 2 | NJG-0009: Scheduled system state backup of the DC | 🔄 |
| 3 | NJG-0010: Health-report scripts on Windows and Linux | ✅ |
| 4 | NJG-0011: Linux server backup to the NAS | ⏸️ |
| 5 | NJG-0012: Backup-check script | ⏸️ |
| 6 | CHG-0004 / CHG-0005: DR tests, timed | ⏸️ |
| 7 | NJG-0013: Capacity plan | ⏸️ |
| 8 | NJG-0014: Runbook and root-cause write-up | ⏸️ |

Two facts shaped the plan before anything was touched:

- **Windows Server Backup keeps only one version on a network share**, and it deletes the old copy before writing the new one. A failed run can leave no backup at all, so keeping older copies will be a scripting job.
- **AD Recycle Bin is off** (`EnabledScopes` was blank). Restoring a deleted OU will need a real **authoritative restore** from a system state backup in Directory Services Restore Mode (DSRM).

---

## 3. DSRM Password Reset

DSRM starts the domain controller with Active Directory switched off so AD can be restored from backup. It has its own local password, set when the server was promoted, and I didn't know it. The old password isn't needed to set a new one.

| # | Step | Result |
|:-:|---|:-:|
| 1 | Elevated PowerShell on Decarabia | ✅ |
| 2 | `ntdsutil` → `set dsrm password` | ✅ |
| 3 | `reset password on server null` (null = this server), new password entered twice | ✅ |
| 4 | `quit`, `quit` | ✅ |

```text
ntdsutil
set dsrm password
reset password on server null
quit
quit
```

The new password was generated and saved in a password manager before I typed it in.

> 🧠 **Lesson:** The DSRM password is the key you need only when AD is already broken. Reset it and store it before you need it.

---

## 4. Lab Access Policy: Five Password Tiers

Choosing a DSRM password turned into a short policy for the whole lab, since club members will use it too:

| Tier | Who | Covers |
|:-:|---|---|
| 1. Break-glass | Me only | DSRM. Almost never used, stored only in my vault. |
| 2. Top-level admin | Me only | Domain admin. Used only for admin work. |
| 3. Super users | Me and trusted club members | Infrastructure logins (Linux servers, NAS, router) and the backup service account. Shared through a password manager collection, not sticky notes. |
| 4. Club members | Each member individually | A standard domain account per person, no admin rights, changed at first logon. No shared logins. |
| 5. Test floor | Everyone | Isolated test accounts only. |

> ⚠️ **Documented deviation (lab only):** The test floor uses a deliberately weak, shared password, because test accounts get reset and handed around constantly. **This is not something I would do normally.** In production, every account gets a unique password, and test accounts live in an isolated environment.

> ⚠️ **Documented deviation (lab only):** The NAS's backup service account shares the tier 3 password instead of having its own, to keep setup simple today. **This is not something I would do normally.** A service account's password ends up stored on every machine that uses it, so production would give it a unique password or use a managed service account.

---

## 5. NJG-0008: Bringing the NAS onto the Lab Network

**Request:** Put the NAS on the lab network with a fixed address so it can hold backups.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | NAS (one cable, LAN 1) → patch panel port 12 → Pascal | ❌ NAS screen: *network unavailable* | |
| 2 | Swapped in another patch cable | ❌ No link | That cable was bad, set aside |
| 3 | Known-good cable straight from the NAS to Pascal | ✅ Link light | 💡 The NAS and its port are fine. The fault is in the **port 12 path** of the patch panel. |
| 4 | Panel port 11 → Pascal port 6, NAS → panel port 11 | ✅ Link light | Clean path through the panel |
| 5 | NAS front screen | ✅ 192.168.0.106 | Lease from Decarabia's DHCP |
| 6 | Reserved the address | ✅ | One typo in the cmdlet name; the error message repeated exactly what I'd typed |
| 7 | Listed all reservations | ✅ .101, .104, .105, .106 | My first try used the wrong scope ID |

![Patch panel and Pascal, with the switch's label blurred](images/pascal_and_patch_panel.jpg)

![Rear of the NAS with one cable in LAN 1, labels blurred](images/nas_rear_lan1.jpg)

```powershell
Get-DhcpServerv4Lease -IPAddress 192.168.0.106 | Add-DhcpServerv4Reservation
Get-DhcpServerv4Reservation -ScopeId 192.168.0.0 | Format-List IPAddress, Name
```

> 🧠 **Lesson:** Plugging straight into the switch split the problem in half in one step: the NAS was fine, so the fault was in the patch panel path.

---

## 6. NJG-0008: Regaining Admin Access

The NAS's web page loaded, but I no longer knew its admin login. The drives held nothing, so there was nothing to lose.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Held the recessed reset button on the back for about 4 seconds | ✅ Rebooted | Lenovo's manuals for this NAS family say this resets **security and network settings only**, not data |
| 2 | Web page after the reboot | ✅ Asked for a new admin account | Reset worked as documented |
| 3 | Setup: Office mode, email alerts, Eastern time zone | ✅ | |
| 4 | End of setup | ⚠️ *A volume is already defined using the name Shares* | Looked harmless at the time (see section 8) |
| 5 | Renamed the NAS **tartarus** | ✅ | |
| 6 | Drive Management | ✅ RAID 5, 4 × 232.89 GB, 638.18 GB capacity | 931.54 GB raw minus one drive's worth of parity, minus NAS overhead |
| 7 | System Status | ✅ *The device is operating normally* | Firmware 4.1.414.34909 |

![NAS booting after the reset button, progress bar at 50%](images/nas_front_reset_boot.jpg)

![Drive Management: four 250 GB drives in RAID 5](images/nas_drive_management.jpg)

![The NAS's feature list, including iSCSI, Copy Jobs, and Factory Reset](images/nas_all_features.jpg)

> 📝 The NAS has an **iSCSI** feature. Windows Server Backup treats an iSCSI disk like a local disk, which may get around the one-version limit on network shares. Worth testing later.

> 🧠 **Lesson:** Read the manual before pressing a reset button. A "reset" can mean anything from clearing a password to wiping the drives.

---

## 7. The Domain Controller's Clock

A photo of the NAS's System Status page caught something nobody was looking for: the NAS said **1:22 pm**, and Decarabia's taskbar, in the same photo, said **11:23 AM**. The real time was about 1:22 pm.

![NAS clock at 1:22 pm next to Decarabia's taskbar at 11:23 AM](images/nas_system_status_clock.jpg)

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Checked the time zone | **Pacific** | One problem |
| 2 | `Set-TimeZone -Id "Eastern Standard Time"` | ✅ | The Settings app change didn't seem to save, so I used PowerShell |
| 3 | Taskbar clock | ⚠️ 2:29 pm, about an hour **fast** | The clock itself was also wrong |
| 4 | `w32tm /query /source` | **Local CMOS Clock** | 💡 **Root cause:** the only DC, which every domain member gets its time from, wasn't syncing with any time server, and its time zone was wrong |
| 5 | Set time.windows.com as the source; restarted the time service | ✅ | |
| 6 | `w32tm /resync /rediscover` | ⚠️ *No time data was available*, but the taskbar then showed the correct time | Common right after the service restarts |
| 7 | `w32tm /query /source` | ✅ `time.windows.com,0x8` | The domain now has a trusted clock |

```powershell
Get-TimeZone
Set-TimeZone -Id "Eastern Standard Time"
w32tm /query /source
w32tm /config /manualpeerlist:"time.windows.com,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service w32time
w32tm /resync /rediscover
```

> 🧠 **Lesson:** On a domain controller, both the time zone and the time source matter. Kerberos sign-ins fail when clocks drift more than five minutes apart, and backup timestamps are only useful if they're right.

---

## 8. NJG-0008: A Storage Pool That Was Never Built

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Created a backup service account with its own secured share | ⚠️ Account created, *secured share could not be added* | |
| 2 | Added a share named **Backups** by hand | ❌ *The selected function is not available due to the state of the pools* | The storage itself was the problem |
| 3 | Event Log | Old entries dated **2031**, an improper shutdown on 11/14, and *"The device is configuring storage…"* with no entry saying it finished | Storage setup started and never completed |
| 4 | NAS front screen | **0 B free, 0 B used** | 💡 **Root cause:** there was no working data volume. The 638 GB on Drive Management was what the drives could hold, not proof that a volume existed. |
| 5 | Factory Reset: *Quickly delete all data*, then restart | ✅ | This one rebuilds storage; the reset button doesn't |
| 6 | Setup again, Office mode, automatic time | ✅ No volume error this time | |
| 7 | Front screen | 🥪 *Data protection is being reconstructed*, 48% → 65% over about 1.5 hours | The RAID 5 is being built for real |

> 🧠 **Lesson:** A capacity number isn't proof that a volume exists. "0 bytes free, 0 bytes used" plus a log entry that started and never finished pointed straight at the missing pool.

---

## 9. NJG-0010: PowerShell Health Report

**Request:** Record disk space, CPU, and memory on each server every hour, in a CSV that can be used later for capacity planning.

I ran each reading by hand first to see what it returned, then combined them in the PowerShell ISE.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | `Get-CimInstance Win32_LogicalDisk` | Raw bytes, hard to read | |
| 2 | Free space and size divided by `1GB`, rounded | **899.9** GB free of **930.9** | 💡 Decarabia has about 1 TB, not the 256 GB in my inventory |
| 3 | Percent free | **96.7%** | |
| 4 | `(Get-CimInstance Win32_Processor).LoadPercentage`, several times | 0 to 5% | A single reading jumps around; the trend over many runs is what matters |
| 5 | `FreePhysicalMemory` divided by `1MB` | **12.5** GB free of 16 | This value comes in KB, so dividing by 1MB gives GB |
| 6 | Combined into one `[PSCustomObject]` record | ❌ *Get-CimInstance not recognized* | A missing hyphen; the error named exactly what I'd typed |
| 7 | Sent the record to `Export-Csv -Append` | ❌ *Cannot bind argument to parameter InputObject because it is null* | 💡 The record was never stored in `$row`, so there was nothing to export |
| 8 | Added `$row =`, ran it five times | ✅ Header plus five rows | |

```powershell
Start-Transcript -Path C:\Scripts\health-log.txt -Append

$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
$os   = Get-CimInstance Win32_OperatingSystem
$cpu  = (Get-CimInstance Win32_Processor).LoadPercentage

$row = [PSCustomObject]@{
    Timestamp   = Get-Date -Format "yyyy-MM-dd HH:mm"
    Server      = $env:COMPUTERNAME
    DiskFreeGB  = [math]::Round($disk.FreeSpace / 1GB, 1)
    CpuPercent  = $cpu
    MemFreeGB   = [math]::Round($os.FreePhysicalMemory / 1MB, 1)
}

$row | Export-Csv -Path C:\Scripts\health.csv -Append -NoTypeInformation

Stop-Transcript
```

Saved as `C:\Scripts\Get-HealthReport.ps1`. The transcript lines were added during the troubleshooting in section 10.

> 🧠 **Lesson:** Try each piece by hand before writing the script. By the time I wrote the script, I already knew what every line should return.

---

## 10. NJG-0010: Scheduled Task Fails with Exit Code 1

The task runs hourly as SYSTEM, so it works with nobody signed in.

```powershell
$action  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\Scripts\Get-HealthReport.ps1"
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Hours 1)
Register-ScheduledTask -TaskName "Health Report" -Action $action -Trigger $trigger -User "SYSTEM" -RunLevel Highest
```

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | `Start-ScheduledTask`, then `Get-ScheduledTaskInfo` | ❌ `LastTaskResult` **1**, no new row | The task ran and failed |
| 2 | Ran the task's command by hand | ✅ New rows | 💡 The script works; it fails only when the **task** runs it |
| 3 | Added `Start-Transcript` so the script logs itself | Log entries appeared, but only from my own F5 runs | F5 runs as me, so it proves nothing about the task |
| 4 | Ran **only** the task, then read the log | ❌ No entry as SYSTEM | The task never reached the script |
| 5 | Printed the task's stored arguments | Started with `NoProfile`, not `-NoProfile` | 💡 **Root cause:** a missing dash. PowerShell read `NoProfile` as a command name, couldn't find it, and exited with code 1 before the script ran. |
| 6 | Rebuilt the action, `Set-ScheduledTask` | ✅ | |
| 7 | Ran the task, checked the result | ✅ `LastTaskResult` **0**, log entry as SYSTEM, new CSV row | |

```powershell
Get-ScheduledTaskInfo -TaskName "Health Report" | Format-List LastRunTime, LastTaskResult
(Get-ScheduledTask -TaskName "Health Report").Actions | Format-List Execute, Arguments
Set-ScheduledTask -TaskName "Health Report" -Action $action
```

> 🧠 **Lesson:** When something works by hand but fails on a schedule, compare the two commands character by character. Test the scheduled path on its own, because a manual run can make it look like the task worked when it didn't.

---

## 11. NJG-0010: Bash Health Report on Mothman

Same idea on Linux, over SSH from Decarabia.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | `df -h /` | 217 GB free of 229 | |
| 2 | `free -m`, **available** column | ~3,450 MB of 4 GB | Linux uses spare RAM for cache, so "available" is the honest number, not "free" |
| 3 | `top -bn1 \| grep "Cpu(s)"` | 100% idle | 💡 Linux is case-sensitive: it has to be exactly `Cpu(s)` |
| 4 | Pulled single numbers out with `awk` (row and column) and `tr -d 'G'` | ✅ 217, 3455 | |
| 5 | CPU with `vmstat 1 2`, last line only, 100 minus idle | ✅ 0 | Cleaner to parse than `top` |
| 6 | Wrote the script, `chmod +x`, ran it | ✅ Header plus first row on the first try | |
| 7 | `crontab -e`, hourly | ✅ *installing new crontab* | |

```bash
#!/bin/bash
CSV=~/scripts/health.csv
[ -f "$CSV" ] || echo "Timestamp,Server,DiskFreeGB,CpuPercent,MemFreeMB" > "$CSV"

disk=$(df -BG / | awk 'NR==2 {print $4}' | tr -d 'G')
mem=$(free -m | awk 'NR==2 {print $7}')
cpu=$(vmstat 1 2 | tail -1 | awk '{print 100 - $15}')

echo "$(date '+%Y-%m-%d %H:%M'),$(hostname),$disk,$cpu,$mem" >> "$CSV"
```

```text
0 * * * * $HOME/scripts/health.sh
```

| PowerShell | Bash |
|---|---|
| Not case-sensitive | Case-sensitive |
| `$disk = Get-CimInstance ...` | `disk=$(df ...)` |
| `Export-Csv -Append` | `>>` |
| Task Scheduler | cron |

> 🧠 **Lesson:** The same job in two languages shows the ideas underneath: collect, reduce to one number, append to a file, schedule.

---

## 12. NJG-0009 Prep: Windows Server Backup

| # | Step | Result |
|:-:|---|---|
| 1 | `Install-WindowsFeature Windows-Server-Backup` | ✅ Success, no restart needed |
| 2 | `wbadmin get versions` | *No backup was found*, the recorded starting point |

Terms for the DR tests coming up:

- **RPO (recovery point objective):** how much data I can afford to lose. With nightly backups, up to a day.
- **RTO (recovery time objective):** how long recovery is allowed to take. The DR tests will time this.

---

## 13. Planned: Renaming the Domain to Amala

"Nicea" and "Nicaea" sound the same and have caused spelling mix-ups since Day 01, and the `.local` suffix caused the Linux lookup problem on Day 06. The plan is a new domain, **`amala.internal`**. ICANN reserved `.internal` for private networks in 2024, so it can't clash with a public site or with multicast DNS.

I'll build a new domain and move into it rather than renaming in place with `rendom`. That way the old domain keeps running until cutover, so rollback stays simple. ⏸️ On hold until a tested backup exists.

---

## 14. What I'd Do Differently

- **Check storage health before accounts and shares.** The 0 B free reading on the NAS's front screen would have shown the missing pool right away.
- **Test scheduled tasks on their own.** Running F5 in between muddied the results for a while.
- **Compare clocks on every new device.** A two-hour gap on the only DC went unnoticed until a photo showed it.
- **Verify my own inventory.** Three entries were wrong, and two of them (drive sizes) feed straight into capacity planning.

---

## 15. Result

- ✅ DSRM password reset and stored; five-tier lab access policy written.
- ✅ NAS on the lab network at a reserved 192.168.0.106, renamed **tartarus**, admin access regained.
- ✅ Domain controller's time zone fixed and synced to time.windows.com.
- ✅ Missing NAS storage pool diagnosed; factory reset and RAID 5 rebuild in progress (🔄).
- ✅ PowerShell health report runs hourly as SYSTEM on Decarabia (exit code 1 traced to a missing dash).
- ✅ Bash health report runs hourly with cron on Mothman.
- ✅ Windows Server Backup installed; baseline of no backups recorded.
- 🔄 First backup waits on the NAS rebuild and share.

---

## 16. Follow-ups

- [ ] Confirm the RAID 5 rebuild finished and the front screen shows about 638 GB free
- [ ] Recreate the backup service account and the **Backups** share (the factory reset removed it)
- [ ] Check the SMB version Decarabia negotiates with the NAS (`Get-SmbConnection`); it must not be SMB1
- [ ] NJG-0009: first system state backup of Decarabia to the NAS, timed, then scheduled
- [ ] Mothman: the `rsync` and `cifs-utils` install reported failed fetches; rerun `apt update` and check the network path
- [ ] Give the backup service account its own unique password
- [ ] Move the NAS admin login to tier 3
- [ ] Test the NAS's email alerts
- [ ] Point the NAS's time source at Decarabia
- [ ] Find out what "Enabled with UPS" write caching does without a UPS; consider buying a UPS
- [ ] Test and re-terminate patch panel port 12
- [ ] Rename the NAS's DHCP reservation to tartarus
- [ ] Use one memory unit (GB or MB) in both health CSVs
- [ ] Check Pixie, Mothman, and the laptop clocks against Decarabia
- [ ] Laptop: 65 W USB-C charger and 5 A cable; CMOS batteries for the laptop and Mothman
- [ ] Update the inventory: NAS drives, Decarabia's disk

---

## 17. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Isolating a bad patch panel path by bypassing it | ✅ | ✅ | |
| DHCP reservations | ✅ | ✅ | |
| NAS setup, RAID 5, rebuild, and capacity math | ✅ | | |
| Reading device event logs to find a root cause | ✅ | ✅ | |
| Soft reset vs. factory reset | ✅ | | |
| DSRM password and break-glass account | | | ✅ |
| Tiered credentials, least privilege, service accounts | | | ✅ |
| Time zone, NTP, and why clocks matter for Kerberos | ✅ | ✅ | ✅ |
| PowerShell: CIM queries, objects, CSV export | ✅ | | |
| Task Scheduler as SYSTEM, exit codes, transcripts | ✅ | | |
| Bash: `df`, `free`, `vmstat`, `awk`, cron | ✅ | | |
| Windows Server Backup, RPO and RTO | ✅ | | ✅ |
| Monitoring baselines for capacity planning | | ✅ | |

---
title: "FRITZ!Box 7520 to 7530 Firmware Flash"
date: 2026-12-22
description: "How to put the stock FRITZ!Box 7530 firmware on a FRITZ!Box 7520 Type A to unlock all four Gigabit LAN ports."
---

This puts the stock FRITZ!OS for the **7530** on a **7520 Type A**. On Type A the hardware is the same as the 7530. Only the firmware limits the 7520 (2× instead of 4× Gigabit LAN, USB 2.0 instead of 3.0, plus some missing features). Afterwards the box identifies itself as a 7530.

> **Sources**
>
> These are English notes I wrote from the original German guide and forum threads. They are not a translation.
> - Original guide (German, Apr 2020, updated up to Jun 2021): [bei-den-pilzen.de – Upgrade Fritz!Box 7520 zu 7530](https://bei-den-pilzen.de/post/614637307077738496/upgrade-fritz-box-7520-zu-7530)
> - [ip-phone-forum – Fritz!Box 7520 zu 7530 dauerhaft?](https://www.ip-phone-forum.de/threads/fritz-box-7520-zu-7530-dauerhaft.315219/)
> - [ip-phone-forum – Sammelthema 7530 / 7520](https://www.ip-phone-forum.de/threads/sammelthema-zur-avm-fritz-box-7530-sowie-7520-und-7530-ax.299746/)
> - [BoxMatrix – FRITZ!Box 7520](https://boxmatrix.info/wiki/FRITZ!Box_7520)

> **Check the hardware type first**
>
> Only **7520 Type A** (1&1, item no. 2000-2882) works. On **Type B** (seen since mid-2022) the 7530 firmware either won't install or runs **without a working xDSL modem**. Check the label and BoxMatrix before you start.

## Requirements

- FRITZ!Box 7520 **Type A**
- A **Windows PC** with Ethernet. The AVM recovery tool only runs on Windows.
- A patch cable. A **small switch** between the PC and the box is strongly recommended, because it makes the FTP timing much easier: the switch keeps the PC's link up while the box reboots.
- The 7520 running **FRITZ!OS 7.14**. The original guide says the recovery fails otherwise. Later forum posts dispute this for newer recovery images, so try 7.14 first if anything goes wrong.
- The **7530 recovery tool** (an AVM `.exe`)

> **Getting the recovery file**
>
> AVM removed the old 7.14 downgrade archive. The original guide links to Google Drive mirrors run by a third party. **Treat those as untrusted binaries.** Prefer AVM's own server (`download.avm.de/fritzbox/fritzbox-7530/`, look for a `recover` folder), or compare the file with a known-good hash before running it.

## Back up first

- Export the 7520 settings: *System → Backup*, **with a password**.
- Note your DSL/PPPoE login, SIP/telephony credentials and Wi-Fi keys.
- Write down the box's serial number and its default Wi-Fi key/password from the label.

## Procedure

### 1. Set up the PC's network

1. Give the PC a static IP in the FRITZ!Box default subnet:
   - IP `192.168.178.2`, mask `255.255.255.0`
2. Connect PC → (switch) → FRITZ!Box LAN port.
3. Start a continuous ping in a terminal:

```cmd
ping -t 192.168.178.1
```

### 2. Get into the bootloader (EVA) over FTP

The bootloader only accepts FTP for **a few seconds** after power-on.

1. Unplug the box and plug it back in.
2. **As soon as the ping gets replies**, open FTP in a second terminal:

```cmd
ftp 192.168.178.1
```

3. Log in with user `adam2` and password `adam2`.

> **Easier way in (May 2021 reader tip)**
>
> Start the **7530 recovery tool** (version 7.27 was reported) with the 7520 connected. It fails because it finds no 7530, but the failure window shows the box's IP and leaves the box **waiting in the bootloader**. Then connect over FTP without racing the power cycle or setting a static IP.

### 3. Change the hardware ID

First record the original values, in case you want to go back later:

```text
quote GETENV ProductID
quote GETENV HWRevision
quote GETENV HWSubRevision
quote GETENV firmware_version
```

Then, in the same FTP session, enter one command per line:

```text
quote SETENV ProductID Fritz_Box_HW_236
quote SETENV HWRevision 236
quote SETENV HWSubRevision 1
quote SETENV firmware_version avm
quit
```

What this does: the box now reports itself as a 7530 (HW 236), so the 7530 recovery tool will accept it.

### 4. Run the 7530 recovery

1. **Don't reboot the box.** Start the 7530 recovery tool straight away.
2. Let it finish completely.
3. Set the PC's network adapter back to DHCP.
4. Open `http://192.168.178.1`. The box should come up as a **FRITZ!Box 7530** setup wizard.

### 5. After flashing

- Set up the box again, or restore your backup. One forum user reports that restoring a 7520 backup brought back almost everything, but **DECT handsets and Smart Home devices had to be paired again**.
- Check that **all 4 LAN ports** link at Gigabit.
- Check DSL sync and the line stats under *Internet → DSL Information*.

## Updates afterwards

- **Automatic online updates are unreliable** on a converted box. Install updates **manually** with the full 7530 `.image` file: *System → Update → FRITZ!OS File*.
- One forum user updated two converted 7520s from 7.57 to 7.59 with the 7530 `.image` file and had no problems. Another reports FRITZ!OS 8.x running fine (using modfs).
- The update notice may keep popping up. Turning off the automatic update check is the usual workaround.
- Download only from `download.avm.de/fritzbox/fritzbox-7530/`. **Not** from the `fritzbox-7530-ax` folder, which is a different device.

> **Is it still worth it? (as of Dec 2026)**
>
> AVM now ships FRITZ!OS 8.x for the stock 7520 as well, so the firmware gap is smaller than it was in 2020. The main things you gain are the 2 extra Gigabit LAN ports, USB 3.0 and quicker updates. Compare the current 7520 and 7530 release notes before you start.

## Going back to a 7520

Unverified. Forum users report switching back and forth with the AVM recovery tools. Critics on ip-phone-forum argue that `SETENV ProductID` doesn't really turn the box into a 7530, so the clean way back is to set the variables to their original values (the ones you recorded in step 3) and then run the **7520** recovery.

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| FTP connection refused or times out | You missed the window. Use a switch, start FTP the moment ping replies, or use the recovery tool trick from step 2 |
| Recovery tool can't find the box | The SETENV values didn't stick, or the box rebooted before the recovery. Run step 3 again |
| Recovery fails partway | The 7520 isn't on 7.14. Recover to 7520 7.14 first, then try again |
| No DSL sync after the flash | Probably a **Type B** unit. Go back to the 7520 firmware |
| Info LED flashing red | Run the recovery for whichever model ID is currently set |

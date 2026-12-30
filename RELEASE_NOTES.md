# W5PL Driver for DL2MAN (tr)uSDX — beta 2026-12-30

Audio and CAT over the (tr)uSDX's single USB cable for WSJT-X and other digital-mode programs. Based on trusdx-audio
by SQ3SWF and PE1NNZ.

> **Windows: CAT now works when the COM8/COM9 pair is missing.** On some PCs the virtual COM ports never appear and the
> driver couldn't find COM9. It now switches CAT to the network by itself and shows the WSJT-X settings to use.
> Everything from beta 2026-12-24 is included (the radio is un-keyed when the driver closes).

## New
- **Windows, automatic CAT over TCP:** if COM9 doesn't exist when the driver starts, CAT moves to `127.0.0.1:4542`.
  In WSJT-X set **Serial Port** to `127.0.0.1:4542` and **PTT Method** to **CAT**. Audio settings are unchanged.
  PCs where COM8 works keep using it.
- The likely cause is the bundled virtual COM port program, whose vendor requires a paid licence on 64-bit Windows.
  This isn't confirmed on an affected PC.

## Tested
- 31 automatic tests against a simulated radio.
- The compiled Windows driver (Windows 11 ARM64 VM without COM9, simulated radio): it switched to TCP, answered CAT, keyed and un-keyed, and
  kept working after a reconnect.

**Not tested yet:** the automatic switch on an Intel/AMD PC, with WSJT-X or with a real radio, and this version's setup
programs. Reports welcome.

## Downloads

| File | For |
|---|---|
| `Setup_W5PL_truSDX_Driver_beta_x64.exe` | Windows 10/11 on Intel/AMD. CAT on **COM8**, or **127.0.0.1:4542** if COM8 is missing. |
| `Setup_W5PL_truSDX_Driver_beta_arm64.exe` | Windows 10/11 on ARM (Snapdragon / Copilot+). CAT on **127.0.0.1:4542**. |
| `W5PL-truSDX-Driver-beta-2026-12-30-macos-linux.zip` | macOS (`macOS/install.sh`), Linux (`linux/install.sh`) and the network bridge for a Pi. |
| `SHA256SUMS.txt` | Checksums of the files above. |

**Updating:** Windows: run the new setup over the old one. macOS/Linux: replace the folder and run `install.sh` again.
Read the **[manual](https://github.com/jwheeler188/W5PL-truSDX-Driver/blob/main/MANUAL.md)**, and do your first
transmit test at **low power**.

## Known limitations
- Firmware 2.00x: using the radio's buttons or knobs while WSJT-X is connected can crash the radio; the driver
  recovers. Set filter, volume and TX Drive before starting WSJT-X. After a crash, check the radio's settings.
- Receive audio is 8-bit at 7812 samples/s. The radio's **volume sets the receive level**: use 10–12.
- Network radio: the bridge has no password; use it on your home network only. Weak Wi-Fi needs `--net-buffer 600`.
- Windows ARM64: CAT over the network only (no COM port, no RTS/DTR PTT).
- The installers aren't code-signed: Windows SmartScreen shows a warning (More info → Run anyway).

Full list with measurements: [CHANGES.md](https://github.com/jwheeler188/W5PL-truSDX-Driver/blob/main/CHANGES.md).

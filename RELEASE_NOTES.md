# W5PL Driver for DL2MAN (tr)uSDX — beta 2026-12-24

Audio and CAT over the (tr)uSDX's single USB cable for WSJT-X and other digital-mode programs. Based on trusdx-audio
by SQ3SWF and PE1NNZ.

> **Safety fix: closing the driver now un-keys the radio.** Until now, closing the driver's window (or `kill`) while
> transmitting ended it without telling the radio to stop. It also left the radio's speaker muted. Everything from
> beta 2026-11-10 is included (network radio, streaming reset, `--tx-gain`). Updating is recommended.

## New
- **Clean exit:** when the driver stops (window closed, `kill`, Ctrl+C, and on Windows also log-off and shutdown), it
  sends `;RX;` to un-key the radio, then `;UA0;` to switch audio streaming off, so the radio's speaker comes back.
- **Network radio bridge:** does the same one second after the laptop disconnects, and when the bridge stops.
  Update the copy on your Pi: replace the folder, then run `linux/install-netbridge.sh` again and restart the service
  (`sudo systemctl restart trusdx-netbridge`).
- **Manual:** WSJT-X's Pwr slider is uneven with this radio; set the power with TX Drive on the radio instead.

A crash, a forced end (Task Manager, `kill -9`) or a pulled cable still gives the driver no chance to un-key a radio on
USB. Keep an eye on the radio while transmitting.

## Tested
- 24 automatic tests against a simulated radio, on Linux, macOS and Windows.
- The compiled Windows driver (Windows 11 ARM64 VM, simulated radio): closing the window while receiving and while
  transmitting un-keyed and switched streaming off, within 0.6 s. Beta 2026-11-10 sent nothing in either case.

**Not tested yet:** the clean exit with a real radio, and this version's setup programs. Reports welcome.

## Downloads

| File | For |
|---|---|
| `Setup_W5PL_truSDX_Driver_beta_x64.exe` | Windows 10/11 on Intel/AMD. CAT on **COM8**. |
| `Setup_W5PL_truSDX_Driver_beta_arm64.exe` | Windows 10/11 on ARM (Snapdragon / Copilot+). CAT on **127.0.0.1:4542**. |
| `W5PL-truSDX-Driver-beta-2026-12-24-macos-linux.zip` | macOS (`macOS/install.sh`), Linux (`linux/install.sh`) and the network bridge for a Pi. |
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

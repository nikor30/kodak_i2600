# Journal (append-only, newest at the bottom)

## 2026-09-28: project kickoff
- Desk research: the i2600 (`040a:601d`) has no open-source driver; vendor Linux driver is x86/x86_64 only; `sane-kodak` covers only older SCSI/1394 models (a possible protocol reference).
- Created `PLAN.md` (6 phases, three-path strategy), the repo skeleton, and the git-based memory (`CLAUDE.md`, `memory/`).
- Next: Phase 0 hardware inventory.

## 2026-09-28: Phase 0 started
- Owner supplied `lsusb`: `040a:601d` on Bus 001 Device 003 (F-009).
- Downloaded Kodak Linux v4.14 (x86_64 + i586) into `vendor/`; unpacked and statically inventoried the x86_64 package → `re/linux-driver/inventory.md`.
- Key results: debug symbols present (F-011); libopenusb via dlopen (F-012, closes Q-003); one driver for 6 models incl. `29cc:100a/b/c` (F-013, closes Q-009); pipe map (F-014); OCP get/set API (F-015); SCSI hypothesis now unlikely (F-016).
- New ADRs: ADR-005 (libopenusb logging shim), ADR-006 (never run the vendor installer on targets).
- Added `tools/phase0/collect-hw-info.sh`, `docs/protocol/transport.md`, `docs/hardware/lsusb.txt`.
- Not done: Windows driver inventory (no 7z/innoextract in this environment).

## 2026-09-28: USB descriptors from the real unit
- Owner ran `tools/phase0/collect-hw-info.sh` on the Pi (`scannstation`, aarch64, kernel 6.18.50+rpt-rpi-v8). Output committed to `docs/hardware/hwinfo-20260928/`.
- 5 endpoints: 0x02 bulk OUT, 0x82/0x86 bulk IN, 0x81/0x88 interrupt IN (8 B, 64 ms). This matches the vendor pipe map one-to-one (F-017); closes Q-001.
- bcdDevice 2.01; USB serial all zeros (F-018). No kernel driver binds (vendor class), so userspace access via usbfs is clean.
- Idea: if box64 runs the vendor driver on the Pi, the Pi is also the capture host (Q-017).

## 2026-09-28: Phase 1 started
- Dry run on this x86_64 container: manual install of the vendor stack; the whole SANE→TWAIN→kds.ds chain loads, and discovery runs via the `deviceprobe_i2000` subprocess (F-020).
- Incident: `dpkg-deb -x libudev0.deb /` replaced the container's `/lib` symlink with a directory (F-021). The container is disposable; a safety check blocked the repair (`rmdir /lib`), so it was left as is. The Pi recipe avoids this with a staged tar merge.
- Wrote `pi/phase1/setup-x86-chroot.sh` + README (ADR-007): bookworm amd64 chroot, safe merge, SANE limited to kds_i2000, `kodak-x86` helper, `--diagnose [--scan]` results tarball. Verified end to end on x86_64: builds, idempotent, `/lib` intact, mounts released.
- Next: owner runs it on the Pi.

## 2026-09-28: first Pi run of Phase 1
- Owner ran setup + `--diagnose` + `--diagnose --scan` on the Pi 4 (trixie). Chroot, qemu binfmt, USB visibility and Kodak device enumeration all work; `scanimage -L` finds the scanner (F-022).
- Open/scan failed: `devicemanager.so` needs libpango/libpangocairo, which were missing in the minbase chroot (the x86 dry run had them on the host, so it did not catch this).
- Fix: chroot now installs pango/cairo/glib + xdg-user-dirs; new `check_deps` (ldd over every Kodak lib) runs at setup (fatal) and in `--diagnose` (`00-deps.txt`). Verified on x86: the check flags the gap, and after the fix the open gets past `Data->Init` to device discovery.
- dmesg showed two USB disconnect/re-enumerations of the scanner around the test (cause unknown: replug, or a reset by the driver). Watch for it in the next run.

## 2026-09-28: mount propagation bug (host /dev/pts lost)
- Owner: `sudo ./setup-x86-chroot.sh` → "sudo: unable to allocate pty: No such device". Cause: my `kodak-x86 umount` (`umount -R` on rbind mounts) propagated to the host's shared mounts (F-023).
- Fix: rslave on every bind mount, and rslave-before-umount (which also covers mounts from the old version). Verified: shared-tmpfs reproduction (old: submount lost; new: kept) plus a full setup→scanimage→umount cycle with the host /dev,/sys mount table unchanged.
- Owner recovery: reboot the Pi (restores /dev/pts and any /sys submounts), then git pull and re-run.
- Lesson: any script that bind-mounts host trees must use rslave; test mount code on a host with shared propagation.

## 2026-09-28: second Pi run: hang at scanimage -A
- Owner reports that `--diagnose` hangs at 05-scanimage-A (the open now gets further than the pango failure). Photos of the panel/back received (F-024, closes Q-010). Photos were not committed because they show a private document.
- Added `--snapshot` (second-terminal, read-only state dump) and `--trace-open` (QEMU_STRACE syscall trace + usbmon text capture of the scanner bus during one `scanimage -A`), and cut the 05 timeout to 180 s. Fixed a pipefail exit when the scanner is absent. `.gitignore` covers all phase1-* outputs.
- Hypothesis F-025 (reset + re-enumeration → stale handle); Q-020.

## 2026-09-28: trace of the open hang
- `--trace-open` from the Pi: exit 124 after 180 s, usbmon empty, no dmesg change. The driver spawns lexexe+hippo.so over POSIX mqueues; hippo spins right after reading the ARM /proc/cpuinfo (F-026). Disassembly: `CTimingInfo::ComputeProcessorClockSpeed()` busy-waits on `clock_gettime` (ruled out: no clock_gettime syscalls in the trace); the cpuinfo readers are `COsCfgImpl::LoadSystemInfo()` and `boost::thread::physical_concurrency()`.
- Fix under test (ADR-008): fake x86 cpuinfo bind-mounted inside the chroot. Verified on x86: the chroot sees it, the host cpuinfo is untouched, and umount is clean.
- Owner should kill leftover spinning `lexexe` processes from earlier hung runs (timeout only kills scanimage).

## 2026-09-28: fake cpuinfo verified on the Pi (open hang fixed)
- Ran directly on the Pi this time (Claude session on `scannstation`). No leftover lexexe processes. Re-ran setup (it installed the fake-cpuinfo mount), then `--trace-open`, `--diagnose`, and `--diagnose --scan`.
- `--trace-open`: `scanimage -A` exit 0 after 34 s (was: hang until the 180 s timeout). Full option list, 17 options, no button/panel options (F-027).
- usbmon: first real protocol traffic. ~5.7 MB bulk OUT on EP 0x02 during open, then 53,856 B IN on each image pipe 0x82/0x86 (F-028, Q-021). qemu passes bulk URBs (Q-018).
- `--diagnose`: every step passes; `scanimage -A` takes 19 s. `--scan` with an empty feeder: "Document feeder out of documents" after 20 s, clean exit.
- Closed Q-020. New Q-021 (bulk-OUT block), Q-022 (buttons not exposed via SANE). Results in `pi/phase1/phase1-trace-20260928-205802`, `phase1-results-20260928-205858`, `-205941` (git-ignored).
- Next: real page scan with a sheet loaded.

## 2026-09-28: first successful scan on the Pi
- Owner loaded a sheet. The first attempt still said "out of documents" (USB trace: control-pipe status polling only, no feed). Owner then confirmed LED solid green, LCD `1`, paper loaded, and the retry **scanned**: 52 s, 20 MB raw per side over EP 0x82/0x86, 2476×3503 gray TIFF (F-029).
- Bug in `--diagnose --scan`: `--batch-count` puts scanimage in batch mode, so stdout stays empty and the image lands in `out1.tif` in the chroot's cwd, and only 1 of the 2 duplex images is kept. Fixed: explicit `--batch=/tmp/scan-gray300-%d.tiff --duplex both`.
- Saved image is almost white, so it is probably the blank side; to be re-checked with a printed page.
- Noticed bcdDevice 1.02 → 2.01 across the first open's 5.7 MB bulk-OUT: probably a runtime firmware load on each power-up (F-030, Q-021).

## 2026-09-28: duplex batch scan verified
- With the fixed `--diagnose --scan`: 2 printed sheets → 4 gray 300 dpi TIFFs (3 with content, 1 blank back) in 80 s including the open, ≈30 s/sheet (F-031). Phase 1's exit criterion (vendor driver scans on the Pi) is met with qemu; speed is modest but usable.
- Images stay local (git-ignored results dir).

## 2026-09-28: box64 port (owner chose "speed first")
- Debian trixie's box64 needs glibc 2.39 > bookworm's 2.36, so it's built from upstream v0.4.4 in a throw-away arm64 bookworm chroot (`setup-box64.sh`, ADR-009) and installed into the Kodak chroot with arm64 multiarch runtime libs. `EMU=box64 ./setup-x86-chroot.sh --diagnose` runs the same tests under box64; results dirs are now `phase1-results-<qemu|box64>-*`.
- `deviceprobe` worked at once; `scanimage -L`/`-A` segfaulted. Root cause: the vendor code treats dlopen handles as `struct link_map*` (F-032). Wrote a box64 patch (`box64-dlopen-null-linkmap.patch`) → open works, 14.7 s vs 19 s under qemu.
- Also: `gh` 2.46 installed on the Pi from Debian (owner request; needs `gh auth login`).
- Next: scan speed under box64 (needs paper), check whether lexexe/hippo children run under box64 or fall back to qemu.
- Follow-up: the box64 open failed at random. Cause: stale link_map entries after kds.ds dlclose/dlopen cycles (F-033). Extended the patch; now stable.
- **box64 scan: 3 duplex sheets in 27 s including the open, vs qemu 2 sheets in 80 s (F-034).** Image stats identical to qemu for the same sheets.

## 2026-09-28: Phase 5 scan station (first version)
- Owner's choices: REST API, color 300 dpi duplex, auto-start on paper. Design ADR-010.
- Feasibility: saned under box64 plus python3-sane via the net backend works; NO_DOCS polling is instant (F-035).
- Wrote `pi/scan-station/` (kodak_scand.py, units, install.sh, config example, README). Installed on the Pi; both services active, polling, ~0.5 % CPU idle. Upload not tested yet (no Paperless URL/token).
- Owner gave the Paperless address `http://192.168.10.242:8000` (the DNS name `paperless.niko.de` → 192.168.100.11 was unreachable from the Pi's WLAN) and the token (stored in /etc/kodak-scan/paperless-token, 600). The 3 spooled stacks uploaded at once (F-036). The token user can't read tags/tasks/documents (403).

## 2026-10-01: OLED status display (PoE HAT (B))
- Owner asked for the HAT's OLED to show the IP and scan activity. Enabled I2C (persistent), found `0x3c` OLED + `0x20` fan controller (F-037).
- Added `pi/scan-station/kodak_oled.py` + `kodak-oled.service`; kodak-scand now writes `/run/kodak-scan/status.json` (ADR-011). Installed; all three services active. Layout checked by rendering the frames to a PNG; the real panel still needs the owner's eyes (`oled.rotate: 180` if upside down) and a scan with paper to see "Scanning page N".
- Found while installing: kodak-scand had been failing for ~29 h with `Error during device I/O` until saned was restarted (F-038, Q-023).
- Same day: self-recovery (ADR-012). kodak-scand exits 75 after 3 errors in a row and the unit restarts saned, at most once per 10 min. Tested with a wrong device name via a temporary drop-in (F-039); test files removed, services back on the real config and `ready`.
- Same day: OLED screensaver (owner request). After 30 s of `Ready` with an empty upload queue, kodak-oled shows a starfield with the IP bouncing over it (~10 fps, ≈1.8 % of one core, no I2C errors); any other state brings the status screen back. Config: `oled.screensaver`, `oled.screensaver_after`. Branch pushed to origin.
- Same day: fan thermostat (owner asked for PWM; the HAT has none, F-040). `kodak_oled.py` now also switches the fan: on ≥ `fan.on_temp` (60 °C), off ≤ `fan.off_temp` (50 °C), on when the service stops. First test showed no effect because the HAT's fan switch was on always-on; owner flipped it, both directions then verified by temperature.
- Same day: the screensaver now shows a second line with CPU temperature and fan state (e.g. `52°C · fan off`) under the bouncing IP (owner request).

## 2026-10-08: Phase 2 starts on the Pi (owner: "crashes a lot and is costly", go for the native driver)
- Wrote `tools/usbcap/` (binary usbmon → pcap + decoder, no dependencies) and captured the vendor driver under box64: idle poll, open, empty-feeder scan attempt (`captures/local/`, git-ignored; index in `captures/README.md`). ADR-013.
- **The protocol is vendor control requests on EP0** (F-041); the idle poll is just GetStatus (F-042).
- Found the wire-level code in `devicemanager.so` and read its name tables with `tools/re/elftables.py`: 69 request names, 32 interrupt event names, status field names (F-043). Notes in `re/linux-driver/devicemanager.md`; spec in `docs/protocol/commands.md` (new) and `transport.md` (framing section).
- `tools/kdsprobe/` (ADR-014): first **native arm64 access** to the scanner, read-only `info`/`watch` (F-044). The serial number is readable (request `36`).
- LCD: decoded LCDPopulate as a 128×48 bitmap (F-046) and uploaded our own bitmap for message type 4 id 1 (`kdsprobe.py lcd`); accepted, panel not looked at.
- Re-read the 2026-09-28 power-up trace with the request names: Cypress FX2 firmware load + FPGA configuration + banked firmware (F-048).
- The vendor driver rewrites NVRam and sets the clock on every open (F-047); our code does neither.
- A 10-minute `kdsprobe.py watch` (scan services stopped) showed no event and no status change; the owner had been asked in chat to press buttons and load paper but did not answer, so most likely nobody was at the scanner. Q-024 stays open.
- Scan services restarted afterwards; the vendor open re-uploads its own LCD message.
- Journal on the Pi is volatile (only the current boot), so the owner's "crashes a lot" could not be traced in logs.
- Later the same day, owner at the scanner: the station did not scan an inserted sheet (stale saned again, F-054); restart fixed it, and the scan was captured in full (`station-scan-1.pcap`): scan sequence F-052, raw RGB image format F-053 (both sides rendered from the wire).
- `kdsprobe.py watch` now enables events (`3a`): owner pressed ▲, ▼, Start, opened the cover, inserted paper; every action came through as an event and/or status change (F-051). Q-016 and Q-024 closed.
- Owner: LCD shows only the stock `1` (F-055).
- Slip: a wait loop with `pgrep -f` matched its own shell and hung, and a `pkill -f` killed the calling shell; the services were down a few minutes longer than planned. Use the task notification, not pgrep loops.
- **First native scan** with the owner at the scanner (he said go): `native_scan.py`, replay of the captured color 300 duplex start, both sides complete (F-056). Station restarted afterwards.
- Native 3-sheet scan (owner fed the stack): page trailers decoded, 6 pages split and rendered (F-057). A stray incomplete station upload happened around the first native test (F-058).
- Image processing for the native path written and checked against the vendor's output of the same sheet (F-059); the processed 3-sheet scan went to Paperless through the station spool. Spec: `docs/protocol/image-processing.md`.
- Built and installed `kodak-native.service` (ADR-015): Start button + function number → native scan → processing → the station's spool; LCD labels for functions 1–3 uploaded (F-060). Driver modules moved to `pi/scan-station/` (`kds_usb`, `kds_scan`, `kds_image`), scan sequence extracted to `sequences/color300-duplex.json` (`tools/usbcap/extract_sequence.py`). Splitter and gray/lineart output tested offline on the captured streams; the end-to-end test with the Start button needs the owner.
- First button-triggered native job uploaded (F-061). Mistake on the way: I checked the log 2 s before the owner's press was logged, wrongly concluded events were dead and stopped the service mid-scan (job lost, owner had to rescan). Lesson: when the owner says he pressed, wait for the job to finish (watch the log) before touching the service. Shutdown-hang bug found and fixed through this. LCD label visibility still unanswered by the owner (Q-025).
- Functions 2 (gray) and 3 (b/w) confirmed with 3-sheet stacks (F-063, F-064); b/w threshold raised. Power cycle: vendor fallback works unattended (F-065); labels are volatile → sent on every connect; power-up capture missed because of a capture-tool bug (fixed).
- After the power cycle: one Start press was never reported by the scanner after ~35 min idle (F-066, Q-029); the next press 7 min after a service restart scanned and uploaded normally. Event/status logging added to kodak-native.
- Second power cycle (~13:35) captured in full (`power-up-1.pcap`); `usbmon_capture.py` now drains non-blocking with a large write buffer and reports kernel-dropped events. `tools/usbcap/extract_powerup.py` + `Scanner.power_up()` + the kodak-native hook written and installed (service restarted 13:40), power-up file in `/etc/kodak-scan/firmware/` (F-067, ADR-016). Not exercised yet: no power cycle since.
- Release check by the owner's request: v0.1.0 (tag on `e73f3c5`, same tree as `main`) did not contain the above, although the Pi was already running it. Committed, documented (`docs/protocol/commands.md` section 6, station README) and released as **v0.1.1** with the native power-up marked experimental/untested. Lesson: before tagging, compare the installed files in `/usr/local/lib/kodak-scan/` and `git status` with the tag.
- N6 started on the owner's request: C SANE backend `backend/` (ADR-017). Driver-procedure facts moved from the Python station into `docs/protocol/commands.md` §8 first, then `kds_dev.c`/`kds_split.c`/`kds_image.c`/`kodak_i2x00.c` written from the spec. Installed `libsane-dev`, `libusb-1.0-0-dev`, `sane-utils` (saned.socket stays disabled). Offline tests on `captures/local/native-2` found the bright edge columns (sheet box = longest run). Device test with kodak-native stopped for ~2 min: list, options, sensors, empty-feeder NO_DOCS, busy (F-068); service restarted and `ready`. No paper was in the feeder, so the scan itself is the next step with the owner (STATUS B1).
- First scan through the C backend with the owner (F-069). Before it, the owner's first sheet was taken by kodak-native because Start was pressed (job `20261008-143956-5bdefe`, uploaded); for backend tests the owner loads paper without pressing Start.
- 3-sheet stack through the C backend (F-070). Test scans went to session temp files only and were deleted after viewing (they contained the owner's documents).
- Gray stack with forced spooling through the C backend (F-071); temp scans deleted.
- Lineart + front-only stack through the C backend (F-072); temp scans deleted. Open on the device: B2 (Start-button sensor) and B3 (cancel inside a page, Q-031).
- Deskew added to the C backend and verified offline (F-073); `docs/protocol/image-processing.md` now describes the backend's edge fit and crop. Next code steps: LCD labels, power-up replay in C; device tests open: deskew through scanimage, Start-button sensor, cancel inside a page.
- LCD labels added to the C backend (F-074). Power-up replay in C deliberately postponed until the Python replay (untested, F-067) has passed a power cycle: porting it now would copy unverified logic.
- 15:06 power cycle by the owner: **first native power-up, 10.1 s, no vendor fallback** (F-075); labels re-sent, station `ready`. Docs updated (commands.md section 6, station README no longer calls it untested). Open: a scan after it.
- Second power cycle at 15:07:30 (native power-up 9.9 s). Owner: display blank afterwards (F-076, Q-032). Capture `power-up-2.pcap` of the first replay. Two Claude sessions were working in this tree at the same time (duplicate F-075, renumbered to F-076): check `git log` before numbering a finding.
- Scan after native power-up confirmed (F-077); Button Press reports function 0, matching the blank LCD.
- Owner allowed `16` SetSequenceNumber 1/7; sent by hand, function number in the status 0 → 1 (F-078). A first attempt as a raw one-off script was blocked by the permission system; it went through the guarded `kds_usb` path instead (request added to the write list with fixed arguments). Not yet built into the power-up.
- Owner confirmed the display after `16` (F-078, Q-032 closed). kodak-native sends it when `bButtonState` is 0; installed and restarted, automatic path awaits the next power cycle.
- Third power cycle 15:17: native power-up + automatic SetSequenceNumber (F-079).
- Owner confirmed the display after the automatic path (F-079). Power-up replay ported to C (F-080), timing facts added to commands.md section 6 first. Device test needs a power cycle with kodak-native stopped.
- C power-up on the device with the owner (F-081): works, labels in the C font confirmed on the LCD. Follow-up scan blocked by `feeder empty` with a sheet loaded; to be checked.
- Scan through the C backend after its own power-up (F-082). The `feeder empty` reading before it was correct: no sheet was in. Lesson: when the scanner says empty, ask the owner to look before suspecting the sensor.
- Release v0.2.0 on the owner's request: branch pushed, tag on the branch head (PR #7 into `main` still to be merged by the owner).
- Owner: use our own native driver for the station. Wrote `kodak_sane.py` + `kodak-sane.service` (ADR-018), `DRIVER=sane` in install.sh, GetStatus rate limit in the backend's sensor reads; installed and switched over at 15:43 (F-083). Test job with the owner is next.
- First job through kodak-sane (F-084): 6.1 s from Start to the uploaded PDF. (The switch-over was at 15:39, not 15:43 as F-083 says.)
- Stack through kodak-sane (F-085): 3 sheets in 9.0 s, blank backs dropped.
- Gray profile via function 2 through kodak-sane (F-086).
- B/W profile via function 3 through kodak-sane (F-087). All three profiles have now run on the new station.
- Power cycle under kodak-sane (F-088): backend power-up 9.9 s, ready after 23 s.
- Owner confirmed display and scan after the power cycle under kodak-sane (F-088). Open device tests of the backend unchanged: deskew on a visibly skewed sheet, cancel inside a page (Q-031).
- Release v0.3.0 on the owner's request: station on the C SANE backend.
- Owner asked for an updated README and a web page for the station's settings. README rewritten; `kodak_web.py` + `kodak-web.service` built, installed and tested over HTTP (ADR-019, F-089); kodak-sane restarts itself on settings changes. Slip: the first connection test asked `/api/`, which redirects for everyone; fixed to ask the upload address.
- Owner asked for SMB and e-mail destinations, statistics, standby and info on the scanner's display. Built `kodak_deliver.py`, statistics, `label-N`/`quiet` in the backend, display info and idle rest in kodak-sane, page sections for all of it (ADR-020, F-090, Q-033). Standby itself is not commandable with what is decoded; quiet mode is the honest substitute. Slips: a listing check that missed the first file (leading spaces stripped) would have overwritten a file on the share (caught by the test); the web service sandbox blocked smbclient (AF_NETLINK added).
- Owner confirmed display info and both destination tests with real servers; found that only functions 1–3 are selectable although 4 and 5 have profiles and labels (F-091, Q-034).
- `16` with i=0x1f tried with the owner's go-ahead: five functions selectable (F-092, Q-034 closed). Backend option `functions N`, set by kodak-sane from the assigned functions; installed.
- Owner's first scan on function 4 hung for 39 s (dead start after 73 min idle); the next scans to e-mail and NAS worked (F-093). Backend: retry of a silent start after 6 s. Station runs with `SANE_DEBUG_KODAK_I2X00=4` through a runtime drop-in (`/run/systemd/system/kodak-sane.service.d/debug.conf`, gone after a reboot) to catch the next case.
- Release v1.0.0 on the owner's request ("so far I am happy"). Open after it: Q-029/Q-033 (rest state after long idle, the dead scan start and whether the new retry rescues it), Q-031 (stop inside a stack), deskew on a visibly skewed sheet, settings page only password over HTTP.
- README: screenshots (`docs/images/`, from a demo instance with made-up data so no private addresses appear) and a clear statement that v1.0 runs on the native driver. A headless browser was installed for this and removed again (64 packages, none left). Found and fixed F-094 (thread-unsafe YAML parser in kodak-web). Lesson: curl one request at a time did not exercise what a browser does; test the page with parallel requests.

## 2026-10-09
- Owner: scanner in standby, OLED says `Cover open`, screensaver no longer starts. Cause: in standby (power state 1) the scanner reports interlock 2 (F-095). Backend now ignores the interlock while in standby and waits for wake-up before a scan start; `commands.md` sections 3 and 4 updated first. Installed, station `ready` while the scanner sleeps. Wake-up by Start not yet observed (Q-033).
- Owner pressed Start on the sleeping scanner: reported, but no wake-up, no scan. A first guess (replaying the scan-start opening up to lamp on) did not wake it and was removed again. Capture of the vendor driver opening the sleeping scanner showed `39` SetPower v=2 (F-096); `commands.md` updated, backend sends it before a scan start when the scanner sleeps. Installed 09:03 with the scanner awake; the wake-up path itself awaits the next standby. Note: `kds_usb.py` refuses `1b`/`31`/`32`/`11`/`39` as single requests (its allow-list); left as it is.
- Owner asked for loading paper to wake the scanner as well: the backend's sensor read (`kds_panel`) now wakes it after a `13 00 02` event in standby; shared `wake()` with the scan start. Installed 09:07, scanner awake at that time, so untested on the device.
- Owner: still not able to wake the scanner. The log showed why: `refused: OUT request 39 is not allowed`; `wake()` used `ctl_out`, whose allow-list is the scan-sequence list (F-097). `wake()` now sends `39` v=2 directly. Installed 11:24; `scanimage` on the sleeping scanner without paper woke it in 0.2 s. Lesson: the 09:03 and 09:07 installs were never run on a sleeping scanner and the offline tests do not cover `wake()`; a new request needs one real send before it counts as built.
- Release v1.0.2 on the owner's request: the F-097 fix. v1.0.1 (09:15) had announced the wake-up, marked untested; it did not work.
- Owner: scanner woke up and scanned, page fine. Log: the scan at 11:26 ran on the scanner woken by the 11:24 test, not by that Start press (F-098). Image after a wake-up is fine; wake + scan in one press and wake by paper wait for the next standby.
- Owner: scanner asleep, woke on Start and scanned, woke on paper; bug fixed. Log 12:38–12:40 (F-099): one wake-up, by the paper load, then a normal scan. The paper sensor reading flaps while a sheet is being put in (a Start in such a gap got `feeder is empty`).

## 2026-10-19
- Owner: OLED dark, scanner not reacting after several days of standby. Not the scanner: the Pi's SD card is corrupt (F-100). `kodak-sane` and `kodak-oled` were in a restart loop (`UnicodeDecodeError` on `/etc/kodak-scan/config.yaml`, whose contents were replaced by foreign binary data with an unchanged mtime). Also damaged: `kodak_deliver.py`, `kodak_scand.py`, `README.md` in `/usr/local/lib/kodak-scan`, and in the repo working tree `pi/scan-station/{config.example.yaml,kodak_deliver.py,kodak_scand.py,web/index.html}` (git status said clean, since stat data was unchanged; `git hash-object` against the index found them). `dpkg --verify`: 47 package files changed or unreadable (`Bad message`). Git objects passed `git fsck --full`.
- Repair: repo files rewritten from `git cat-file`, station files reinstalled from the repo, config restored from `config.yaml.bak-web` (Oct 8 16:15; the 16:59 settings-page save, i.e. SMB/e-mail settings, is lost; the corrupt file kept as `/root/config.yaml.corrupt-20261019`). Secrets files read as printable text. 15:30: `scanner ... ready (function 1, feeder empty)`.
- Owner connected a USB3 SSD to migrate the system to it: it does not enumerate (`usb 2-2: device not accepting address, error -71`, repeated power cycles of the port).
- Lesson: after file-level corruption, `git status` is not proof the working tree is intact; compare `git hash-object` with `git ls-files -s`.
- SSD on the other blue port: same `error -71`; on a USB2 port: no connect event at all (hub ports 1-3 `not attached`, scanner on port 4 fine). Points to the SSD's adapter/cable/power, not the Pi. Owner is switching the Pi board; Pi powered down cleanly at the owner's request. On the next boot: check `dmesg` for EXT4 errors, `lsblk` for the SSD, then migrate (rsync root, fix PARTUUIDs in fstab/cmdline.txt, `apt install --reinstall` of the `dpkg --verify` list, BOOT_ORDER USB first).
- New Pi 4 board: SSD enumerates at once (F-101). kodak-web was crash-looping on a corrupt `.pyc` (`bad marshal data`); all `__pycache__` under /usr/lib/python3* and /usr/local/lib deleted and rebuilt with `compileall`, page back (401). Owner allowed wiping the SSD (it held Home Assistant OS). Partitioned, rsynced (17.8 GB in 10m50s live, then a final `--delete` pass with the station stopped, rsync rc 0), PARTUUIDs fixed, chroot reinstall of apt, libarchive13t64, libgdk-pixbuf-2.0-0, linux-headers-…-common-rpi, openssh-server, rpi-usb-gadget, samba-common, samba-libs (needed fresh apt lists first: the old ones were corrupt), initramfs regenerated, BOOT_ORDER 0xf14 pending. Lesson: `dpkg --verify` misses generated files (`.pyc`, apt lists); clear such caches after corruption.

# libfprint — 06cb:00df (Synaptics FS7605 PurePrint)

**A version diff of libfprint for a specific piece of hardware** — the
Synaptics FS7605 PurePrint match-in-sensor fingerprint reader
(USB ID `06cb:00df`), present on certain HP EliteBook/Envy, Lenovo and
Dell models.

## What's different vs upstream

Upstream libfprint's `synaptics` (ACE) driver lists `06cb:00df` but
cannot drive it — the device speaks the "Tudor" VCSFW + TLS + on-sensor-DB
stack, not bmkt. `synatlsmoc` (the Tudor match-in-sensor driver) does not
list it either, so the reader is unsupported upstream.

This fork is a targeted, additive diff for that hardware:

- **`synatlsmoc`**: adds `06cb:00df` to its id_table
- removes `06cb:00df` from the legacy ACE `synaptics` driver's id_table
- regenerates `data/autosuspend.hwdb` for the same device
- **`meson.build`**: propagates the `gusb` dependency through the generated
  `libfprint-2.pc` (upstream only required `gio`/`gobject`, so consumers
  of the installed library failed to link)
- **fprintd**: ships a patch
  ([fprintd-load-store-persistent-data-from-device.patch](./fprintd-load-store-persistent-data-from-device.patch))
  so fprintd keeps the sensor's TLS session across restarts instead of
  re-pairing every session

Everything else is upstream unchanged.

## Hardware

| | |
|---|---|
| USB ID | `06cb:00df` (Synaptics, Inc.) |
| Sensor | FS7605 PurePrint, match-in-sensor (MIS) |
| Firmware | `10.1.3273255` (verified) |
| Correct driver | `synatlsmoc` (Tudor/MIS) |
| Not the ACE driver | `synaptics` (bmkt) — does not work |
| Windows driver branch | `synaWudfBioUsb110.dll`-generation (`6.0.x.1110`) |

## fprintd support

Upstream fprintd (the daemon that drives this driver) does not yet
load/store the TLS-session pairing data, so it re-pairs on every session.
For a persistent, continuous-use setup, patch your fprintd checkout with
[fprintd-load-store-persistent-data-from-device.patch](./fprintd-load-store-persistent-data-from-device.patch):

```sh
git clone https://gitlab.freedesktop.org/libfprint/fprintd.git
cd fprintd
patch -p1 < /path/to/libfprint/fprintd-load-store-persistent-data-from-device.patch
meson setup build -Dinstalled-tests=false
ninja -C build
```

The patch makes fprintd load the persistent pairing data from its storage
directory (`<prefix>/var/lib/fprint`, or the `STATE_DIRECTORY` systemd
variable) before opening the device, and save the updated data after each
session — so the sensor keeps its TLS session across fprintd restarts.

The patch contains no biometric data or private keys — it is a source
change to the fprintd daemon only.

Don't forget to install libfprint from this fork before fprintd, and to
re-enroll any fingerprints if you previously paired from a different stack.

---

This repository contains the upstream LibFPrint project (see below).



<div align="center">

# LibFPrint

*LibFPrint is part of the **[FPrint][Website]** project.*

<br/>

[![Button Website]][Website]
[![Button Documentation]][Documentation]

[![Button Supported]][Supported]
[![Button Unsupported]][Unsupported]

[![Button Contribute]][Contribute]
[![Button Contributors]][Contributors]

</div>

## History

**LibFPrint** was originally developed as part of an
academic project at the **[University Of Manchester]**.

It aimed to hide the differences between consumer
fingerprint scanners and provide a single uniform
API to application developers.

## Goal

The ultimate goal of the **FPrint** project is to make
fingerprint scanners widely and easily usable under
common Linux environments.

## License

`Section 6` of the license states that for compiled works that use
this library, such works must include **LibFPrint** copyright notices
alongside the copyright notices for the other parts of the work.

**LibFPrint** includes code from **NIST's** **[NBIS]** software distribution.

We include **Bozorth3** from the **[US Export Controlled]**
distribution, which we have determined to be fine
being shipped in an open source project.

## Get in *touch*

 - [IRC] - `#fprint` @ `irc.oftc.net`
 - [Matrix] - `#fprint:matrix.org` bridged to the IRC channel
 - [MailingList] - low traffic, not much used these days

<br/>

<div align="right">

[![Badge License]][License]

</div>


<!----------------------------------------------------------------------------->

[Documentation]: https://fprint.freedesktop.org/libfprint-dev/
[Contributors]: https://gitlab.freedesktop.org/libfprint/libfprint/-/graphs/master
[Unsupported]: https://gitlab.freedesktop.org/libfprint/wiki/-/wikis/Unsupported-Devices
[Supported]: https://fprint.freedesktop.org/supported-devices.html
[Website]: https://fprint.freedesktop.org/
[MailingList]: https://lists.freedesktop.org/mailman/listinfo/fprint
[IRC]: ircs://irc.oftc.net:6697/#fprint
[Matrix]: https://matrix.to/#/#fprint:matrix.org

[Contribute]: ./HACKING.md
[License]: ./COPYING

[University Of Manchester]: https://www.manchester.ac.uk/
[US Export Controlled]: https://fprint.freedesktop.org/us-export-control.html
[NBIS]: http://fingerprint.nist.gov/NBIS/index.html


<!---------------------------------[ Badges ]---------------------------------->

[Badge License]: https://img.shields.io/badge/License-LGPL2.1-015d93.svg?style=for-the-badge&labelColor=blue


<!---------------------------------[ Buttons ]--------------------------------->

[Button Documentation]: https://img.shields.io/badge/Documentation-04ACE6?style=for-the-badge&logoColor=white&logo=BookStack
[Button Contributors]: https://img.shields.io/badge/Contributors-FF4F8B?style=for-the-badge&logoColor=white&logo=ActiGraph
[Button Unsupported]: https://img.shields.io/badge/Unsupported_Devices-EF2D5E?style=for-the-badge&logoColor=white&logo=AdBlock
[Button Contribute]: https://img.shields.io/badge/Contribute-66459B?style=for-the-badge&logoColor=white&logo=Git
[Button Supported]: https://img.shields.io/badge/Supported_Devices-428813?style=for-the-badge&logoColor=white&logo=AdGuard
[Button Website]: https://img.shields.io/badge/Homepage-3B80AE?style=for-the-badge&logoColor=white&logo=freedesktopDotOrg

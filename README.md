# can-on-android

Talks to the Charge Control Module (CCM) of the Hyundai Ioniq 28 kWh from the browser of an Android phone. No app and no PC needed.

**Open the page: https://uhi22.github.io/can-on-android/**

> **Experimental:** this is a hobby project without any warranty. Use it at your own risk.

## What it does

- **Read version:** reads software version (F195), part number (F187) and hardware version (F193), and tells whether the [patch for an adjustable DC charge current](https://github.com/uhi22/Ioniq28Investigations/tree/main/CCM_ChargeControlModule_PLC_CCS/patchingForFeatureAdjustableChargeCurrent) fits.
- **Read flash:** saves code, data and shadow flash as a ZIP file, with the same files as `readout.py --folder`. For this, the CCM is switched into its bootloader and restarted at the end.

It never writes to the flash of the CCM. All data stays on the phone.

## What you need

- Android phone with USB OTG and Chrome (the page uses WebUSB)
- FYSETC UCAN with candleLight firmware (gs_usb)
- USB-C data cable
- Connection to the OBD connector: CAN-H pin 6, CAN-L pin 14, ground pin 5

## How to use it

1. Connect the UCAN to the OBD connector and to the phone.
2. Switch the car on. It must be parked and not charging.
3. Tap "Connect UCAN", then "Read version" or "Read flash".

If something does not work, the log at the bottom of the page helps.

Do not publish a flash read-out: it contains the manufacturer's firmware and data of your module.

## Status

- Read version: works in a car.
- Read flash: tested with a simulated CCM only, not yet in a car.

## Questions

In the [thread in the GoingElectric forum](https://www.goingelectric.de/forum/viewtopic.php?t=102193) (German).

## License

GNU General Public License, version 3 or later, see [LICENSE](LICENSE). The protocol logic is ported from [Ioniq28Investigations](https://github.com/uhi22/Ioniq28Investigations).

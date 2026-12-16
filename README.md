# can-on-android

Liest im Browser eines Android-Handys die Softwareversion des Lademoduls (CCM) im Hyundai Ioniq 28 kWh aus. Ohne App und ohne PC.

**Seite öffnen: https://uhi22.github.io/can-on-android/**

> **Experimentell:** Das ist ein Bastelprojekt ohne Gewähr. Nutzung auf eigene Gefahr.

## Was die Seite macht

- Sie liest Softwareversion (F195), Teilenummer (F187) und Hardwareversion (F193) per Diagnosedienst 0x22.
- Sie zeigt an, ob der [Patch für einstellbaren DC-Ladestrom](https://github.com/uhi22/Ioniq28Investigations/tree/main/CCM_ChargeControlModule_PLC_CCS/patchingForFeatureAdjustableChargeCurrent) zur Version passt.
- Sie liest nur und schreibt nichts ins Steuergerät. Die gelesenen Werte bleiben auf dem Handy.

## Was man braucht

- Android-Handy mit USB-OTG und Chrome (die Seite nutzt WebUSB)
- FYSETC UCAN mit candleLight-Firmware (gs_usb)
- USB-C-Datenkabel
- Verbindung zur OBD-Buchse: CAN-H Pin 6, CAN-L Pin 14, Masse Pin 5

## Benutzung

1. UCAN mit der OBD-Buchse und dem Handy verbinden.
2. Auto einschalten. Es muss stehen und darf nicht laden.
3. „UCAN verbinden“ und dann „Version lesen“ tippen.

Wenn es nicht klappt, hilft das Protokoll unten auf der Seite.

## Fragen

Im [Thread im GoingElectric-Forum](https://www.goingelectric.de/forum/viewtopic.php?t=102193).

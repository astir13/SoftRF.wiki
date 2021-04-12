# This is the online help page for pilots operating a astir13 forked SoftRF

## Swith ON

* connect the battery to the aircraft,
* switch the main switch of the aircraft into ”ON” position, to provide external power to the SoftRF,
* press the SoftRF Power button into position ”ON” and hold it there for 2 seconds, then release it to middle position,
* observe the Flarm LED or a LED besides the SoftRF power switch turn on,

## checking status in the cockpit

* check that the SoftRF is having GNSS reception, the ”GPS” LED on the Flarm LED device shall be permanently green and on, as shown in Figure 3
* check that the SoftRF is transmitting by e.g. checking that the LED marked ”TX” on the Flarm LED device is blinking green once per second, it is located just above the ”GPS” LED;
* if other aircrafts are around, and their SoftRF (or compatible devices) are switched on, check that you receive their signal, shown on a connected XCSoar device or by observing that the ”RX” LED on the Flarm LED is blinking, it is located just above the ”TX” LED;

you can also observe the little dipsplay in the SoftRF, description see below.

## In-flight switch OFF

To switch OFF your SoftRF in flight, i.e. because you get distracted by too many alerts during aero-tow or otherwise, just switch the SoftRF power switch into the ”OFF” position and leave it there. The SoftRF will shut down after 5 seconds.

## In-flight Power Outage

If the aircraft’s main power supply fails during flight, the SoftRF will continue to operate on power provided by the internal battery. The duration of operation depends highly on the charge in the battery, but should last at least for 60 minutes with an external Flarm LED supplied as well.

So don't use the FlarmLED indicators as a sign for a well-operating internal power supply of the plane, you might very vell just be on the FLARM internal backup battery supplying only the FLARM and it's display.

## Switch OFF after flight (auto-power off)

To switch off your SoftRF at the end of the flight:
* switch off the main power supply of the aircraft,
* observe the SoftRF to continue operation for the next 10 minutes and then to shut down itself automatically (this extends the life of the battery because it is not stored fully charged)
The auto-shutoff function only happens when the GNSS measured speed is below 10kt for at least 10 minutes while external power is off.

## Connecting XCSoar via Bluetooth

* enter the Android Bluetooth settings menu on your mobile device running XCSoar
* scan for other devices
* the list of devices should show ”SoftRF-ABCDEF” where ABCDEF is the Device ID of your device (visible on the little display in the SoftRF and on a sticker visible for the pilot)
* press on the ”SoftRF-ABCDEF” device to pair the SoftRF
* open XCSoar in flying mode
* open the XCSoar Config/Devices menu
* identify a unused device that says ”Disabled” and select it,
* press the ”Edit” button in the bottom,
* for the Port, select the ”SoftRF-ABCDEF” device you just paired before,
* for the Driver, select ”FLARM”,
* for thee K6Bt, select ”OFF”,,
* press OK

## little display content
The SoftRF contains a little OLED display with status information, mostly for debugging.
![Display](https://github.com/astir13/SoftRF/blob/master/documents/usermanual/display.jpg)

* top left: ”ID” and below the Device ID
* top right: ”PROTOCOL” and below ”L” for Legacy (= Flarm v6 compatible)
* left middle: ”RX” and to the right ”0”: the number of received packages from other transmitters
* middle middle: ”TX” and to the rigth ”772”: the number of transmitted packages, shall increase by 1 each second (roughly), when GNSS reception is working; if not incrementing, the GNSS reception might be bad (aircraft inside hangar, or GNSS antenna blocked)
* lower left: ”BAT” and to the right ”4112mV” the internal battery voltage, is about 4160mV when fully charged and 2500mV when empty.
* lower right: ”0” counting from ”0” to ”5” when in ”OFF” position before the SoftRF shuts down

The same information can be seen over the WIFI connection to the SoftRF, i.e. when in flight. See the [Manual](https://github.com/astir13/SoftRF/blob/master/documents/usermanual/binaries/usermanual_1.3e_r1.pdf) for details.

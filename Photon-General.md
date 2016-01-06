# General information about the Particle Photon

### Device Modes (RGB LED)

LED color sequence   | Meaning
---------------------|---------------------
Breading cyan        | Connected to wifi and cloud (This is what you want)
Flashing magenta     | Loading app or updating firmware
Slow flashing blue   | Listening mode (to input Wi-Fi info)
Flashing green       | Trying to connect to the internet through Wi-Fi
Fast flashing cyan   | Connecting to the cloud
Breading green       | Cloud is not connected
Breading white       | Wi-Fi module is off
Red SOS              | Call a doctor
Steady cyan          | Unexpected (see below to fix)


### Configure Wi-Fi credentials

- Connect the module to USB
- Press `SETUP` button for 3 seconds (Slow flashing blue)
```
$ particle setup wifi
```
- Follow the instructions and wait module to reboot
- A brand new module might download new firmware at first connection (this can take up to 5 minutes)
- Module should have "breading cyan" LED as final status


### Troubleshoot - Safe Mode

In safe mode the Photon will connect to the cloud and not run user application.

Hold `SETUP` button on boot until flashing magenta.


### Troubleshoot - Steady cyan

User code is producing unexpected error and prevents device from operating.

- Connect Photon to USB port
- Press and hold both the `RESET` and `SETUP` buttons simultaneously.
- Release only the `RESET` button while continuing to hold the `SETUP`
- Release the `SETUP` button once the device begins to blink yellow.
```
$ particle flash --usb tinker
... 
Flash success!
```

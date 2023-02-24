- A z endstop where the tip of the nozzle drives on a switch (like the standard
  Voron V1/V2 enstop). **It does not work with the virtual pin of the probe as an endstop!**
  It is not necessary to have a Voron printer, but this type of endstop.
- A magnetic switch based probe at the print head - instead of the standard inductive probe
  (e.g. [this one from Annex](https://github.com/Annex-Engineering/Quickdraw_Probe),
  or the popular drop in replacement [KlickyProbe](https://github.com/jlas1/Klicky-Probe)
  with many mounting options)
- Both, the z endstop and the mag-probe are configured correctly and homing and QGL are working.
- The file "z_calibration.py" has to be copied into the folder `klipper/klippy/extras`.
  Klipper will then load this file when it finds the "[z_calibration]" configuration section.
  This will not interfere with the Moonraker's Klipper update since git ignores unknown
  files.
- It is good practice to use the probe switch as a normally closed contact. Then, the macros
- can detect if the probe is properly attached/released. The plugin is also able to detect that
  the mag-probe is attached to the print head - otherwise it will stop!
- (My previous Klipper macro to compensate for the temperature dependent expansion of the
  z endstop rod is **not** needed anymore.)

>:point_up: **Note:** After copying the Python script, a full restart of the Klipper service
> is required to load it!
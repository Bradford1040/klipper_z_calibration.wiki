To install this plugin, you need to copy the file `z_calibration.py` into the `extras`
folder of Klipper. Like this:

```bash
/home/pi/klipper/klippy/extras/z_calibration.py
```

An alternative would be to clone this repo and run the `install.sh` script. Like this:

```bash
cd /home/pi
git clone https://github.com/protoloft/klipper_z_calibration.git
./klipper_z_calibration/install.sh
```

It's safe to run the install script multiple times.

See the [Moonraker Update Manager](#moonraker-update-manager) section for more information.

### Moonraker Update Manager

>:bulb: **NEW:** With a recent Moonraker version, the dummy service is no longer
> needed. If you have updated to version 0.9.1, you will need to add the following
> configuration block in your "moonraker.conf" file. The old dummy service
> can be removed by rerunning the install script again. Like:
> `/home/pi/klipper_z_calibration/install.sh`

It's possible to keep this extension up to date with the Moonraker's update manager by
adding this configuration block to the "moonraker.conf" file:

```text
[update_manager client z_calibration]
type: git_repo
path: ~/klipper_z_calibration
origin: https://github.com/protoloft/klipper_z_calibration.git
install_script: install.sh
managed_services: klipper
```

This requires that you clone this repository into your home directory (e.g. /home/pi):

```bash
git clone https://github.com/protoloft/klipper_z_calibration.git
```

The installation script assumes that Klipper is also installed in your home directory under
"klipper": `${HOME}/klipper`.

>:point_up: **NOTE:** If your Moonraker is not on a recent version, you may get an error
> with the "managed_services" line!
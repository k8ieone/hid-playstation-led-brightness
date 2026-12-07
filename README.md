# hid-playstation-led-brightness

Experimental patch on top of the mainline `hid-playstation` driver adding
player LED brightness control for the DualSense (PS5) controller, exposed
through the standard Linux LED subsystem.

This is built and packaged as a DKMS module (same module name,
`hid-playstation`, so it fully replaces the stock one) so it can be tested
without permanently patching the kernel.

## How it works

The DualSense output report has an undocumented-but-known
`led_brightness` byte (already present, but unused, in the upstream
driver's `struct dualsense_output_report_common`) that sets a single,
shared brightness level (`Bright`/`Mid`/`Dim`) applied to whichever of
the 5 player indicator LEDs are currently lit. It is not a per-LED
brightness control.

This patch wires that field up:

- Each of the 5 `player%d` LED classdevs now has `max_brightness = 3`
  instead of `1`.
- Writing brightness 0 to any of them turns that particular LED off, as
  before.
- Writing brightness 1-3 to any of them turns that LED on *and* sets the
  shared brightness level used by all currently-lit player LEDs (1 =
  dimmest, 3 = brightest). Since the hardware only has one shared level,
  the last LED classdev written to "wins".

See the comment above `dualsense_player_led_get_brightness()` in
`hid-playstation.c` for the exact bit-level details.

## Building manually

```
make
```

Produces `hid-playstation.ko` against the currently running kernel
(`uname -r`). Requires the matching `linux*-headers` package installed.

## Installing via DKMS

Since this module has the exact same name as the in-tree
`hid-playstation` driver, unload the stock one first:

```
sudo rmmod hid_playstation

sudo git clone <this repo> /usr/src/hid-playstation-led-brightness-0.1.0
sudo dkms install -m hid-playstation-led-brightness -v 0.1.0
sudo modprobe hid-playstation
```

## Removing / restoring stock hid-playstation

```
sudo modprobe -r hid-playstation
sudo dkms remove -m hid-playstation-led-brightness -v 0.1.0 --all
sudo rm -rf /usr/src/hid-playstation-led-brightness-0.1.0
sudo modprobe hid-playstation
```

DKMS installs into the kernel's `/extra` module directory, which
`depmod` prefers over the in-tree `kernel/` directory, so
`modprobe hid-playstation` picks up the patched module automatically
once installed (a fresh plug/replug of the controller, or a reboot, may
be needed for the driver to reprobe).

## Testing brightness control

With a DualSense connected, find its player LEDs:

```
ls /sys/class/leds/ | grep player
```

Turn on player LED 1 at various brightness levels:

```
echo 1 | sudo tee /sys/class/leds/*:player1/brightness   # dim
echo 2 | sudo tee /sys/class/leds/*:player1/brightness   # medium
echo 3 | sudo tee /sys/class/leds/*:player1/brightness   # bright
echo 0 | sudo tee /sys/class/leds/*:player1/brightness   # off
```

`dmesg` can be used to check for probe/registration errors.

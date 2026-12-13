> Note: Bench testing was done on a Windows laptop with WSL. The Jetson setup follows the same idea, with the packages installed in the Docker container (see the last section).

**For Connection:** The controller plugs into a VINT Hub (6 ports) over a VINT cable, and the hub connects to the computer by USB. The controller on its own has no USB port.

### 1. Windows: Install the Phidget Drivers and Control Panel

Install from https://www.phidgets.com/docs/OS_-_Windows. This installs the drivers and the Control Panel, which is useful for **quickly checking that the board and motor work**. The Windows install does not carry over to WSL, so the Linux packages in step 3 are needed separately.

### 2. Forward the USB Device into WSL

WSL can't see the USB devices by default. `usbipd-win` hands a Windows USB device to WSL.

In Powershell(admin), once:
```
winget install --interactive --exact dorssel.usbipd-win
wsl --shutdown
```

Then (also in powershell):
```
usbipd list                          # find the VINT Hub's BUSID (vendor ID 06c2)
usbipd bind --busid <BUSID>          # admin, once per device
usbipd attach --wsl --busid <BUSID>  # after every unplug, reboot or WSL restart
```

While attached to WSL, the device disappears from Windows. Can verify through Control Panel as that will say **No Devices Found**.

### 3. WSL Install Phidget Library

```
sudo apt install usbutils
lsusb                                # should list "Phidgets ... 6-Port USB VINT Hub" (06c2)
curl -fsSL https://www.phidgets.com/downloads/setup_linux | sudo bash -
sudo apt install libphidget22
```
Check that the package and the udev rules (they let a normal user open the device) were installed:

```
dpkg -l | grep -i phidget
ls /lib/udev/rules.d/ /usr/lib/udev/rules.d/ /etc/udev/rules.d/ 2>/dev/null | grep -i phidget
```

**Important:** udev rules only apply when the device node is created. After installing the rules, detach and re-attach the device (`usbipd detach --busid <BUSID>`, then `usbipd attach --wsl --busid <BUSID>`).

### 4. Python Environment
```
mkdir ~/phidget-driver && cd ~/phidget-driver
python3 -m venv venv
source venv/bin/activate
pip install Phidget22
```

### 5. Confirm what's plugged in and where
Run this to list every Phidget Channel.

```
import time
from Phidget22.Devices.Manager import Manager

def on_attach(manager, ch):
    print(f"{ch.getChannelClassName():20} hub_serial={ch.getDeviceSerialNumber()} "
          f"port={ch.getHubPort()} channel={ch.getChannel()} name={ch.getDeviceName()}")

m = Manager()
m.setOnAttachHandler(on_attach)
m.open()
time.sleep(3)
m.close()
```

Note the class, hub port and hub serial for your motors. Update MotorConfig to match.

### 6. Calibrate the rescale factor (counts to wheel rotations).

By default, position is in raw hall-sensor counts. To get wheel rotations:

1. Set `rescale_factor = 1.0`, `failsafe_ms = 0` and `braking_strength = 0` so the shaft turns freely.
2. Turn the output shaft (wheel) by hand exactly one full turn, three times, and record the count change each time.
3. Average the counts and set rescale_factor = 1 / average_counts.

The following script has a hardcoded `from test import MotorDriver, MotorConfig`. That is because the full script was saved as test (shown in Section 7). 
```
from test import MotorDriver, MotorConfig

# Runs 3 times to get avg value of rescale factor
d = MotorDriver(MotorConfig(rescale_factor=1.0, failsafe_ms=0, braking_strength=0.0))
try:
    d.connect()
    results = []
    for i in range(3):
        input(f"Turn {i+1}: mark the wheel, press Enter, then rotate it exactly 1 full turn by hand")
        start = d.motor.getPosition()
        input("Press Enter when you've completed exactly 1 turn")
        results.append(abs(d.motor.getPosition() - start))
    avg = sum(results) / len(results)
    print(f"counts per wheel rotation: {avg:.1f}  ->  rescale_factor = {1/avg:.6f}")
finally:
    d.close()    # runs even on Ctrl+C
```

**FOR OUR WHEEL:** _558 counts per rotation_, so rescale_factor = 1/558. This depends on the motor's pole count and gear ratio, so it needs to be redone for each motor and gearbox. Checking afterwards, one hand-turned rotation read 1.004. For distance, multiply rotations by wheel circumference: distance = rotations × π × wheel_diameter. Our _wheel diameter of about 250 mm_ is a ruler measurement and still provisional. Re-measure it under load on the rover.

### 7. Run this Test Script

The script as pasted below ramps the motor to 0.4 for 4 seconds, then stops. Note that the rescale factor matches the one found during calibration.

```
#!/usr/bin/env python3
"""
Phidget BLDC motor bring-up test (VINT Hub, port 1).
"""
import signal
import time
from dataclasses import dataclass

from Phidget22.Phidget import *
from Phidget22.PhidgetException import PhidgetException
from Phidget22.Devices.BLDCMotor import BLDCMotor


@dataclass
class MotorConfig:
    """Everything you might want to tune, kept out of the logic below."""
    hub_port: int = 1              # VINT Hub port the controller is plugged into (0-5)
    channel: int = 0               # 0 unless the board has multiple motor channels
    hub_serial: int = -1           # -1 = match any hub. Yours is 757580; set it if you ever have 2+ hubs
    current_limit_a: float = 0.5   # conservative; supply limit unknown. Only applied if the board supports it
    max_velocity: float = 0.4      # hard clamp on commanded velocity (0..1, fraction of full speed)
    acceleration: float = 0.5      # how fast velocity changes per second (0.5 = ~2 s from 0 to full)
    braking_strength: float = 1.0  # 0 = coast to a stop, 1 = full brake
    failsafe_ms: int = 1000        # board stops the motor if it hears nothing for this long
    attach_timeout_ms: int = 5000  # startup only: how long to wait for the device before giving up
    rescale_factor: float = 1 / 558 # 1.0 = raw commutations; current value was calibrated
    data_interval_ms: int = 100    # how often position/velocity updates arrive


class MotorDriver:
    """Controls one BLDC motor channel. For 4 motors, make 4 of these (one per hub port)."""

    def __init__(self, cfg: MotorConfig):
        self.cfg = cfg
        self.motor = BLDCMotor()   # one Phidget "channel" object = one motor

        # Tell the library WHICH device to open (addressing).
        self.motor.setHubPort(cfg.hub_port)
        self.motor.setChannel(cfg.channel)
        if cfg.hub_serial != -1:
            self.motor.setDeviceSerialNumber(cfg.hub_serial)

        # Register event handlers BEFORE opening, or you can miss the first attach event.
        self.motor.setOnAttachHandler(self._on_attach)
        self.motor.setOnDetachHandler(self._on_detach)
        self.motor.setOnErrorHandler(self._on_error)

    # ------------------------------------------------------------------
    # Lifecycle
    # ------------------------------------------------------------------
    def connect(self):
        """Open the channel and wait for the device. Raises PhidgetException on timeout."""
        self.motor.openWaitForAttachment(self.cfg.attach_timeout_ms)

    def close(self):
        """Safe shutdown: stop the motor if we can, then always release the channel."""
        try:
            # If the device never attached (or was unplugged), sending a command would
            # raise "Device not Attached" and hide the real error, so check first.
            if self.motor.getAttached():
                self.stop()
        except PhidgetException:
            pass
        finally:
            self.motor.close()

    # ------------------------------------------------------------------
    # Commands
    # ------------------------------------------------------------------
    def set_velocity(self, v: float):
        """Command a velocity from - to +. Anything beyond +/-max_velocity is clamped,
        so a bad input can't exceed the speed limit you chose."""
        v = max(-self.cfg.max_velocity, min(self.cfg.max_velocity, v))
        self.motor.setTargetVelocity(v)
        self.heartbeat()

    def heartbeat(self):
        """Keep the failsafe from tripping without changing the velocity. Used in this bench test only."""
        if self.cfg.failsafe_ms > 0:
            self.motor.resetFailsafe()

    def stop(self):
        """Command zero velocity. Braking strength decides whether it brakes or coasts."""
        self.motor.setTargetVelocity(0)
        self.heartbeat()

    # ------------------------------------------------------------------
    # Telemetry
    # ------------------------------------------------------------------
    def status(self) -> str:
        """Current state as a printable string. Velocity is a fraction of full speed (-1..1),
        position is in the board's units (depends on its rescale factor)."""
        m = self.motor
        return f"vel={m.getVelocity():+.2f}  pos={m.getPosition():.2f}"

    # ------------------------------------------------------------------
    # Event callbacks (called by the Phidget library, not by us)
    # ------------------------------------------------------------------
    def _on_attach(self, ch):
        """Fires on the first connection AND on every reconnect (cable bump, hub reboot).
        Settings are applied here so a reconnect never leaves the board on its defaults."""
        print(f"Attached: {ch.getDeviceName()} (serial {ch.getDeviceSerialNumber()})")
        self._configure(ch)

    def _on_detach(self, ch):
        """Fires when the device disappears while we're running.
        For now just a print. In reality: flag a fault, publish a diagnostic,
        and stop commanding."""
        print("Detached")

    def _on_error(self, ch, code, description):
        """Board-reported errors (overcurrent, overtemperature, etc). Print for now,
        later route these into diagnostics."""
        print(f"Phidget error {code}: {description}")

    def _configure(self, ch):
        """Apply safe settings. Every setting is attempted independently, so a feature
        this board doesn't have prints a note instead of crashing the whole startup."""
        c = self.cfg

        def try_set(name, fn):
            try:
                fn()
                print(f"  set {name}")
            except (PhidgetException, AttributeError) as e:
                print(f"  note: {name} not applied ({getattr(e, 'details', e)})")

        # Order matters: safety limits first, so they're active before any velocity command.
        try_set("current limit", lambda: ch.setCurrentLimit(c.current_limit_a))
        try_set("acceleration", lambda: ch.setAcceleration(c.acceleration))
        try_set("braking strength", lambda: ch.setTargetBrakingStrength(c.braking_strength))

        if c.failsafe_ms > 0:
            try_set("failsafe", lambda: ch.enableFailsafe(c.failsafe_ms))

        try_set("rescale factor", lambda: ch.setRescaleFactor(c.rescale_factor))
        try_set("data interval", lambda: ch.setDataInterval(c.data_interval_ms))


def main():
    TEST_VELOCITY = 0.4   # actual speed is still clamped by cfg.max_velocity
    RUN_SECONDS = 4
    SETTLE_SECONDS = 1.5  # time to decelerate/brake after the stop command

    driver = MotorDriver(MotorConfig())

    # Ctrl+C sets a flag instead of killing the script mid-command, so the stop
    # sequence below still runs and the motor gets stopped.
    running = True
    def handle_sigint(sig, frame):
        nonlocal running
        running = False
    signal.signal(signal.SIGINT, handle_sigint)

    try:
        driver.connect()

        print(f"Ramping to {TEST_VELOCITY}")
        driver.set_velocity(TEST_VELOCITY)   # acceleration setting ramps this up gradually

        t_end = time.time() + RUN_SECONDS
        while running and time.time() < t_end:
            driver.heartbeat()               # keep the failsafe happy during the test
            print(driver.status())
            time.sleep(0.25)

        print("Stopping")
        driver.stop()

        # Keep heartbeating while the motor settles: a plain sleep longer than
        # failsafe_ms would trip the failsafe (error 4108).
        t_end = time.time() + SETTLE_SECONDS
        while time.time() < t_end:
            driver.heartbeat()
            time.sleep(0.25)
        print(driver.status())               # velocity should read ~0

    except PhidgetException as e:
        # e.code / e.details give the real reason (e.g. access denied, no matching device)
        print(f"Phidget exception {e.code}: {e.details}")
    finally:
        driver.close()                       # always runs, even after errors or Ctrl+C


if __name__ == "__main__":
    main()
```

### 8. Bench Test Results
All tests were run unloaded, with the wheel off the ground, at duty 0.4 or below, using the wheel-rotation rescale factor (1/558). Loaded behavior still needs to be retested on the rover.

| Test | Result | What it means |
| ---- | ------ | ------------- |
| Failsafe (crash or hang) | Passed: The motor stopped on its own after the process was killed. | The 1s board-side failsafe works as a safety net if the software dies. |
| Reverse / Symmetry | Forward: +1.025 rot, Reverse: -1.081 rot | Direction signs behave as expected. The roughly 5% difference is small and likely down to ramp and settle timing, not real asymmetry.
| Duty vs speed | 0.05 → 0.065 rot/s, 0.10 → 0.149, 0.20 → 0.325, 0.30 → 0.484, 0.40 → 0.637 | Speed is roughly linear in duty, at about 1.5 to 1.6 rot/s per 1.0 duty. It's slightly lower below 0.15 (about 1.3 to 1.5), so low-speed control is a bit weak. At 0.4, the wheel does about 0.64 rot/s, or about 0.50 m/s with the provisional 250 mm diameter. The motor moved even at the lowest duty tested (0.05 ≈ 5 cm/s), so there's no measurable dead zone unloaded, though the real threshold may be below 0.05 and will be higher under load. |
| Braking (strength 0 / 0.5 / 1.0, at acceleration 0.5 and 5.0) | ~ | Braking strength had no measurable effect on the unloaded bench. Stop distance from 0.4 duty was set by the acceleration setting: about 0.31 rot (~24 cm) at 0.5, and about 0.06 rot (~5 cm) at 5.0. The board reports the braking strength we set. Braking is expected to matter only under load or inertia (holding on a slope, stopping a heavy rover), so it stays at the default 1.0 and needs retesting on the rover. An earlier, less careful test showed braking 1.0 coasting farther, but it did not reproduce after correcting for the 100 ms position-update lag and interleaving the trials. |
| Temperature | 20.4 °C at idle | The board's TemperatureSensor channel works and can be logged for diagnostics. Check it under sustained load later. |

**Measurement notes:** position updates arrive about every 100 ms (the board's minimum), so any position-based comparison has roughly ±0.06 rot of sampling noise at these speeds. Speeds in m/s use the provisional 250 mm wheel diameter. An extrapolation to full duty (1.0) of about 1.6 rot/s is untested, because max_velocity is capped at 0.4, and it would depend on the supply voltage.


### 9. Notes for Jetson
- No usbipd is needed on the Jetson.
- In the docker image: add the Phidgets apt repo and install `libphidget22` (same as step 3).
- udev rules go on the host jetson since a container can't apply them in the host's device nodes.
- Pass USB into the container: for example `--device=/dev/bus/usb` (or `--privileged` while testing).
- Multiple motors: one MotorDriver per motor, each with its own hub port (or channel). Add a per-motor invert flag for left/right sides.
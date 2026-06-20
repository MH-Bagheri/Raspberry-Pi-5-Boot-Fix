# [Fix/Workaround] Raspberry Pi 5 won't boot after update - Green LED blinks 9 times

### Environment
* **Hardware:** Raspberry Pi 5
* **OS:** Raspberry Pi OS
* **Symptoms:** Device fails to boot after running `sudo apt upgrade` and rebooting. The green activity LED blinks 9 times in quick succession.
* **Failed attempts:** Changing the OS on the SD card doesn't work. Using the standard latest EEPROM recovery via Pi Imager doesn't permanently resolve the issue.

### The Problem
When updating system packages via `apt upgrade`, the Raspberry Pi OS automatically pulls the latest EEPROM (bootloader) firmware. On certain Raspberry Pi 5 board revisions, this newer firmware update breaks the boot process, resulting in the 9-flash error (which typically indicates a memory or boot configuration failure).

Because Raspberry Pi OS automatically schedules an EEPROM update on boot, simply recovering the EEPROM once will fail; as soon as the OS boots, it forcefully "updates" the EEPROM back to the broken version on the next restart.

### The Solution
To fix this, you must flash a known working EEPROM version, boot into a fresh OS *completely offline*, and disable the auto-update services before they can trigger the broken update again.

Here is the step-by-step workaround:

#### Prerequisites
* 2x MicroSD cards
* A computer with Raspberry Pi Imager

#### Step 1: Create the EEPROM Recovery Card
1. Using Raspberry Pi Imager or by downloading the archive manually, flash a specific, stable EEPROM version to **MicroSD #1**.
*(In my case, I used `rpi-boot-eeprom-recovery-2024-09-10-2712-sd`)*.

#### Step 2: Flash the Stable EEPROM
1. Insert **MicroSD #1** into the broken Pi 5 and power it on.
2. Wait for the green LED to turn from solid to rapidly blinking (if a monitor is attached, the screen will turn green). This means the EEPROM is successfully installed.
3. Disconnect the power.

#### Step 3: Boot the OS Offline (CRITICAL)
1. Flash a fresh Raspberry Pi OS onto **MicroSD #2**.
2. Insert **MicroSD #2** into the Pi 5 and power it on.
3. **⚠️ DO NOT CONNECT TO THE INTERNET ⚠️** (Do not plug in an Ethernet cable and skip the Wi-Fi setup). This prevents the OS from immediately downloading the broken firmware.
4. Do **not** turn off or reboot the Pi after this step yet, or the boot cycle will fail again.

#### Step 4: Disable EEPROM Auto-Updates
Open a terminal locally (or via an offline SSH network) and run the following commands to permanently block the EEPROM from updating:

```bash
# 1. Stop the update service immediately
sudo systemctl stop rpi-eeprom-update

# 2. "Mask" the service (links it to /dev/null so it can NEVER start automatically)
sudo systemctl mask rpi-eeprom-update

# 3. Lock the software package so 'apt upgrade' ignores it
sudo apt-mark hold rpi-eeprom

# 4. Remove any pending update "timebombs" that may have already been queued
sudo rm -f /boot/firmware/pieeprom.upd
```

#### Step 5: Final Safety Flash

*Because the OS might have queued a bad update the very first time it booted, it is highly recommended to re-flash the EEPROM one last time.*

1.  Shut down the Pi safely (`sudo poweroff`) and remove the power cord.

2.  Remove the OS card and insert **MicroSD #1** (Recovery Card) again.

3.  Power on, wait for the rapid blinking green light, and power off.

#### Step 6: Done!

1.  Re-insert **MicroSD #2** (OS Card) and boot up.

2.  You can now safely connect to the internet, run `sudo apt upgrade`, and use your Raspberry Pi 5 normally. The system is locked to the stable EEPROM.

### Additional Context

I am posting this here to help anyone else stuck in this boot loop. If the maintainers have more insight into why the newer EEPROM packages trigger the 9-flash error on specific boards, I would love to hear your thoughts!

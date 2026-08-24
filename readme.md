
# Lenovo Yoga Pro 9 16ihm9 - Audio Fix Instructions

This guide explains how to fix audio issues on Lenovo Yoga Pro 9 16ihm9.

Scenario 1 (No Audio):

Modify GRUB settings to resolve audio issues—specifically when no sound is coming from your speakers. The fix works by disabling internal microphone detection, which can sometimes interfere with audio output on certain systems. I encountered this issue on ParrotOS, but the solution may apply to other Debian-based Linux distributions as well. Important: This fix disables your system’s internal microphone, meaning it will no longer be recognized by the operating system. However, external microphones (such as those on headsets or USB devices) should continue to work normally. Start with step 1 and later apply step 2 if audio is muffled.

Scenario 2 (Muffled & Quiet Audio):

If your system detects audio devices correctly, but sound from your speakers is muffled, extremely quiet, you may be facing an issue with speaker initialization or I2C configuration. This is common on certain laptops (such as the Lenovo Yoga 16IMH9) where the onboard audio amplifier needs to be manually configured at boot or resume to function properly. This fix sets up a systemd service that uses a custom I2C script to properly reinitialize the speaker amplifier after each boot or wake event. It ensures consistent, full-quality speaker output without relying on unreliable or missing default configurations. Skip step 1 and go straight to step 2. This fix should work for most Linux-Distributions, not just Debian-based systems.

## Step 1:
Make a backup of the original GRUB configuration:
```bash
  sudo cp /etc/default/grub /etc/default/grub_backup
```
Edit the GRUB configuration file:
```bash
  sudo nano /etc/default/grub
```
Locate the line that looks similar to:
```bash
  GRUB_CMDLINE_LINUX_DEFAULT="quiet splash..."
```
And modify it to include the audio parameter (keep existing parameters):
Note: The exact original line may vary between systems - only add the snd_hda_intel.dmic_detect=0 parameter to whatever is already there.
```bash
  GRUB_CMDLINE_LINUX_DEFAULT="quiet splash snd_hda_intel.dmic_detect=0"
```
After saving the changes, run:
```bash
sudo update-grub
```
Reboot your system for the changes to take effect:
```bash
sudo reboot
```
If you experience issues, restore from your backup:
```bash
sudo cp /etc/default/grub_backup /etc/default/grub
sudo update-grub
sudo reboot
```

## Step 2:
Create a systemd service file by copying the following command into a terminal:
```bash
sudo tee /etc/systemd/system/yoga-16imh9-speakers.service <<EOF
[Unit]
Description=Turn on speakers using i2c configuration
After=suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
[Service]
User=root
Type=oneshot
ExecStart=/bin/sh -c "/usr/local/bin/2pa-byps.sh | logger"
[Install]
WantedBy=multi-user.target sleep.target
Also=suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
EOF
```

Install or ensure the i2c-tools package is installed:

For Debian/Ubuntu based distributions:
```bash
sudo apt update
sudo apt install i2c-tools
```

For Fedora:
```bash
sudo dnf install i2c-tools
```

For Fedora Atomic Desktop:
```bash
sudo rpm-ostree install i2c-tools
```

For Arch Linux:
```bash
sudo pacman -Sy i2c-tools
```

Create the script /usr/local/bin/2pa-byps.sh, copy the following command into a terminal:
```bash
sudo tee /usr/local/bin/2pa-byps.sh <<'EOF'
#!/bin/bash
export TERM=linux
# Some distros don't have i2c-dev module loaded by default, so we load it manually
modprobe i2c-dev
# Function to find the correct I2C bus (third DesignWare adapter)
find_i2c_bus() {
    local adapter_description="Synopsys DesignWare I2C adapter"
    local dw_count=$(i2cdetect -l | grep -c "$adapter_description")
    if [ "$dw_count" -lt 3 ]; then
        echo "Error: Less than 3 DesignWare I2C adapters found." >&2
        return 1
    fi
    local bus_number=$(i2cdetect -l | grep "$adapter_description" | awk '{print $1}' | sed 's/i2c-//' | sed -n '3p')
    echo "$bus_number"
}
i2c_bus=$(find_i2c_bus)
if [ -z "$i2c_bus" ]; then
    echo "Error: Could not find the third DesignWare I2C bus for the audio IC." >&2
    exit 1
fi
echo "Using I2C bus: $i2c_bus"
i2c_addr=(0x3f 0x38)
count=0
for value in "${i2c_addr[@]}"; do
    val=$((count % 2))
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x7f 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x01 0x01
    i2cset -f -y "$i2c_bus" "$value" 0x0e 0xc4
    i2cset -f -y "$i2c_bus" "$value" 0x0f 0x40
    i2cset -f -y "$i2c_bus" "$value" 0x5c 0xd9
    i2cset -f -y "$i2c_bus" "$value" 0x60 0x10
    if [ $val -eq 0 ]; then
        i2cset -f -y "$i2c_bus" "$value" 0x0a 0x1e
    else
        i2cset -f -y "$i2c_bus" "$value" 0x0a 0x2e
    fi
    i2cset -f -y "$i2c_bus" "$value" 0x0d 0x01
    i2cset -f -y "$i2c_bus" "$value" 0x16 0x40
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x01
    i2cset -f -y "$i2c_bus" "$value" 0x17 0xc8
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x04
    i2cset -f -y "$i2c_bus" "$value" 0x30 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x31 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x32 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x33 0x01
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x08
    i2cset -f -y "$i2c_bus" "$value" 0x18 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x19 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x1a 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x1b 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x28 0x40
    i2cset -f -y "$i2c_bus" "$value" 0x29 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x2a 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x2b 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x0a
    i2cset -f -y "$i2c_bus" "$value" 0x48 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x49 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x4a 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x4b 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x58 0x40
    i2cset -f -y "$i2c_bus" "$value" 0x59 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x5a 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x5b 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x00 0x00
    i2cset -f -y "$i2c_bus" "$value" 0x02 0x00
    count=$((count + 1))
done
EOF
```

Make the script executable:
```bash
sudo chmod +x /usr/local/bin/2pa-byps.sh
```

Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now yoga-16imh9-speakers.service
```

Disable power management for the speakers (and undo previous attempts to fix this issue):
```bash
sudo tee /etc/modprobe.d/disable-hda-power-save.conf <<EOF
blacklist snd_hda_scodec_tas2781_i2c
EOF
```

```bash
sudo rm -f /etc/udev/rules.d/99-i2c-power-control.rules
```

## Authors
- [@chrisvanuitert](https://www.github.com/chrisvanuitert)
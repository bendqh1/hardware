## Try Ubuntu (regular)

### Scenario A

```
sudo apt install pciutils
sudo dmesg -w
Connect the eGPU
```

### Scenario B

```
sudo apt install pciutils
sudo dmesg -n 8
sudo journalctl -kf
Connect the eGPU
```

## Ubuntu Installation

Open Ubuntu Terminal and run:

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y pciutils
echo 'Check for any possible errors'
```

Connect the eGPU and run (THIS IS THE ORDEAL):

```
lspci -nn | grep -Ei 'NVIDIA|VGA|3D|Display'
```

Then, for a more detailed PCIe listing:

```
sudo lspci -tv
```

Install Ubuntu's recommended NVIDIA driver:

```
sudo apt install -y ubuntu-drivers-common
sudo ubuntu-drivers list
sudo ubuntu-drivers install
sudo dpkg --add-architecture i386
sudo apt update
```

Reboot the system:

```
sudo reboot
```

Then verify:

```
sudo apt install -y nvidia-settings 
nvidia-smi
nvidia-settings
```

Install Steam:

```
sudo snap install steam
sudo snap connect steam:system-observe
sudo snap connect steam:hardware-observe
steam
```

Inside Steam:
* Open Settings.
* Select Compatibility.
* Enable Steam Play for supported titles.
* Enable Steam Play for all other titles.
* Select the latest stable Proton version.

If necessary, Steam's launch options can specify NVIDIA GPU rendering:
```
nvidia-smi
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia %command%
```

# PCI Passthrough OVMF — Early Binding (Arch Based)

> **Author:** @poce on Discord
>
> After a lot of debugging I found my working configuration for my **RX 9070 dGPU** and **9800X3D iGPU**. Spent 4 days learning about VFIO, Modprobe, dmesg, IOMMU, BIOS advanced configuration, and GPU power states.

---

## Table of Contents

- [Requirements](#requirements)
- [Installing](#installing)
- [Creating the VM](#creating-the-vm)
- [BIOS Config](#bios-config)
- [Linux Config](#linux-config)
  - [Early Binding](#early-binding)
- [Checks](#checks)
- [Recovering System After Break](#recovering-system-after-break)
- [Bibliography](#bibliography)

---

## Requirements

You need **two monitors**, each connected to a different GPU:

- **Monitor 1** — Connected to your dGPU (dedicated GPU → used exclusively by the VM via VFIO)
- **Monitor 2** — Connected to your iGPU / motherboard port (carries the Linux host system)

In my case:
- HDMI from motherboard port → second monitor (9800X3D iGPU, Linux host)
- DisplayPort from GPU port → first monitor (RX 9070 dGPU, passed through to VM)

---

## Installing

Install the required packages (CachyOS / Arch-based):

```bash
sudo pacman -S qemu-full virt-manager swtpm virt-viewer qemu dnsmasq bridge-utils
```

Set iptables as the default network backend:

```bash
echo 'firewall_backend = "iptables"' | sudo tee -a /etc/libvirt/network.conf
```

Add your user to the `libvirt` group:

```bash
sudo usermod -aG libvirt $USER
```

Enable libvirt service and socket:

```bash
systemctl enable --now libvirtd.service
systemctl enable --now libvirtd.socket
```

Autostart the default virsh network:

```bash
sudo virsh net-autostart default
```

Allow traffic from the VM subnet:

```bash
sudo ufw route allow from 192.168.122.0/24
```

Restart the libvirt daemon:

```bash
sudo systemctl restart libvirtd.service
```

---

## Creating the VM

Create your VM **before** configuring the steps below.

It is recommended to use **Windows 11**. Download the ISO from [massgrave.dev](https://massgrave.dev/windows_ltsc_links) — select **"W11 Enterprise LTSC 2024"**, which has no TPM requirement.

When creating the VM in Virtual Machine Manager:

1. Click **"Customize configuration before install"**
2. Under the **Overview** tab, set:
   - **Chipset:** `Q35`
   - **Firmware:** `UEFI`
3. Complete the Windows 11 installation normally, then continue with the steps below.

---

## BIOS Config

> ⚠️ **Make sure your BIOS is updated**, especially if you have a recent GPU.

| Setting | Value | Notes |
|---|---|---|
| Above 4G Decoding | ✅ Enabled | Required for RX 9070 |
| Re-Size Bar Support | ❌ Disabled / Enabled | Not tested enabled |
| **IOMMU** / AMD-Vi / VT-d | ✅ **Enabled** | **Critical — must be enabled** |
| **Kernel DMA Protection** | ❌ **Disabled** | **Critical — causes VM errors if enabled** |
| PCIe Power Management | ❌ Disabled / Enabled | Not tested enabled |
| ErP / EuP | ❌ Disabled / Enabled | Not tested enabled |
| **iGPU Priority** over dGPU | ✅ Enabled | Prevents Linux from defaulting to the dGPU (it will be reserved for the VM) |
| Secure Boot | ✅ / ❌ Either | Disable if having issues |

> ⚠️ **Your Linux kernel must be up to date** if you have a recent GPU. A bleeding-edge distro like CachyOS handles this automatically.

---

## Linux Config

### Nested KVM

Enable nested hypervisor support (persistent):

```bash
echo "options kvm_amd nested=1" | sudo tee /etc/modprobe.d/kvm_amd.conf
```

> If you have an **Intel CPU**, replace `kvm_amd` with `kvm_intel`.

### libvirt Socket Permissions

Uncomment these two lines in `/etc/libvirt/libvirtd.conf`:

```
unix_sock_group = "libvirt"
unix_sock_rw_perms = "0770"
```

### Optional: Ignore MSRs

Edit (or create) `/etc/modprobe.d/vfio.conf` and add:

```
options kvm ignore_msrs=1
```

### mkinitcpio Modules

> ⚠️ **Warning:** Placing wrong parameters here can break your OS. You may need a live CD to recover.

Edit `/etc/mkinitcpio.conf` and ensure the following:

```
MODULES=(vfio_pci vfio vfio_iommu_type1)
HOOKS=(... modconf ...)
```

> On Debian-based systems, the equivalent file is `/etc/initramfs/initramfs.conf`.

Rebuild the initramfs:

```bash
sudo mkinitcpio -P
```

### Find Your GPU's IOMMU Group and IDs

Run this script to list all IOMMU groups and their PCI devices:

```bash
#!/bin/bash
shopt -s nullglob
for g in $(find /sys/kernel/iommu_groups/* -maxdepth 0 -type d | sort -V); do
    echo "IOMMU Group ${g##*/}:"
    for d in $g/devices/*; do
        echo -e "\t$(lspci -nns ${d##*/})"
    done
done
```

**Example output:**

```
IOMMU Group 10:
    00:1d.0 USB controller: Intel Corporation 7 Series/C210 Series Chipset Family USB Enhanced Host Controller #1 [8086:0e26] (rev 04)
IOMMU Group 13:
    06:00.0 VGA compatible controller: NVIDIA Corporation GM204 [GeForce GTX 970] [10de:13c2] (rev a1)
    06:00.1 Audio device: NVIDIA Corporation GM204 High Definition Audio Controller [10de:0fbb] (rev a1)
```

Save **both IDs** (VGA + Audio) from your isolated GPU — you'll need them shortly.

In the example above: `10de:13c2,10de:0fbb`

> The audio device shares the same group as the GPU and ends in `nn.nn.1`.

---

### Early Binding

Add the following parameters to your bootloader config:

- **GRUB:** `/etc/default/grub` → `GRUB_CMDLINE_LINUX_DEFAULT`
- **systemd-boot:** `/boot/loader/entries/arch.conf`

Required parameters:
- `amd_iommu=on` (use `intel_iommu=on` for Intel CPUs)
- `iommu=pt`
- `vfio-pci.ids=XXXX:XXXX,XXXX:XXXX` — replace with your GPU VGA + Audio IDs

**My full example** (yours can be much simpler):

```
GRUB_CMDLINE_LINUX_DEFAULT='nowatchdog nvme_load=YES zswap.enabled=0 vfio-pci.ids=1002:7550,1002:ab40 loglevel=3 amd_iommu=on iommu=pt amdgpu.runpm=0 pcie_aspm=off pci=noaer pcie_port_pm=off video=efifb:off pcie_reset_flr=1'
```

If using GRUB, regenerate the config:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

**Now reboot (or `shutdown -h now`) and cross your fingers. 🤞**

On successful boot:
- **Monitor 1** (connected to the dGPU) → freezes at kernel load or goes blank
- **Monitor 2** (connected to iGPU/motherboard) → boots Linux normally

Verify VFIO claimed your GPU:

```bash
lspci -nnk -s 03:00.0 | grep "Kernel driver"
# Should output: Kernel driver in use: vfio-pci
# Replace 03:00.0 with your actual GPU PCI address
```

Check GPU power state:

```bash
cat /sys/bus/pci/devices/0000:03:00.0/power_state
# Replace 03:00.0 with your actual GPU PCI address
```

- **`D0`** → GPU is ready to be passed through to QEMU ✅
- **`D3hot`** → GPU needs to be rebound before use (see below)

#### Rebind Script (if power state is D3hot)

> I have to run this manually every reboot due to my RX 9070. No known permanent fix yet.

```bash
#!/bin/bash
echo -n "0000:03:00.0" | sudo tee /sys/bus/pci/drivers/vfio-pci/unbind >/dev/null
echo -n "0000:03:00.1" | sudo tee /sys/bus/pci/drivers/vfio-pci/unbind >/dev/null
sleep 1
echo -n "0000:03:00.0" | sudo tee /sys/bus/pci/drivers/amdgpu/bind >/dev/null
echo -n "0000:03:00.1" | sudo tee /sys/bus/pci/drivers/amdgpu/bind >/dev/null 2>&1
sleep 1
cat /sys/bus/pci/devices/0000:03:00.0/power_state
```

#### Add GPU to QEMU

In Virtual Machine Manager, right-click your VM → **Open** → click the ℹ️ icon → **Add Hardware** → add both:
- GPU (VGA) PCI device
- GPU Audio PCI device

Start the VM, use the Spice display to install your GPU drivers, and you're done. 🎉

---

## Checks

Use these commands to verify your configuration at each step.

**Virtualization enabled:**
```bash
lscpu | grep -i virtualization
# Expected: AMD-V or VT-x
```

**KVM modules loaded:**
```bash
lsmod | grep kvm
# Expected: kvm_amd (or kvm_intel)
```

**Nested virtualization enabled:**
```bash
cat /sys/module/kvm_amd/parameters/nested
# Expected: 1
```

**IOMMU active in kernel:**
```bash
dmesg | grep -i iommu
# Expected: multiple lines referencing iommu and PCI groups
```

**List all IOMMU groups:**
```bash
#!/bin/bash
shopt -s nullglob
for g in $(find /sys/kernel/iommu_groups/* -maxdepth 0 -type d | sort -V); do
    echo "IOMMU Group ${g##*/}:"
    for d in $g/devices/*; do
        echo -e "\t$(lspci -nns ${d##*/})"
    done
done
```

**Find your GPU's group by known identifier:**
```bash
#!/bin/bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
    echo -n "Group $(basename $(dirname $d)): "
    lspci -nns "${d##*/}"
done | grep -E "03:00"   # Replace 03:00 with your identifier
```

**VFIO modules loaded:**
```bash
lsmod | grep vfio
# Expected: vfio listed
```

**GPU and Audio claimed by VFIO:**
```bash
lspci -nnk -s 03:00.0   # Replace with your GPU PCI ID
lspci -nnk -s 03:00.1   # Replace with your GPU Audio PCI ID
```

Expected output:
```
03:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 48 [Radeon RX 9070/9070 XT/9070 GRE] [1002:7550] (rev c3)
       Subsystem: Sapphire Technology Limited Device [1da2:4499]
       Kernel driver in use: vfio-pci
       Kernel modules: amdgpu

03:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 48 HDMI/DP Audio Controller [1002:ab40]
       Subsystem: Advanced Micro Devices, Inc. [AMD/ATI] Navi 48 HDMI/DP Audio Controller [1002:ab40]
       Kernel driver in use: vfio-pci
       Kernel modules: snd_hda_intel
```

---

## Recovering System After Break

If your system broke after config changes, the most likely causes are a bad parameter in `/etc/default/grub` or `/etc/mkinitcpio.conf`.

### Case 1: GRUB is still accessible

1. Press `Shift`, `Esc`, or arrow keys at boot to stay on the GRUB menu
2. Highlight your Linux entry and press `e` to edit
3. Remove the problematic parameters from the `linux` line — leave only the default ones from your distro
4. Press `Ctrl+X` or `F10` to boot

If this doesn't work, the issue is likely in `mkinitcpio.conf` → proceed to Case 2.

### Case 2: GRUB is inaccessible

Boot from a **live ISO**, then:

```bash
lsblk
sudo mount /dev/sda /mnt         # Replace /dev/sda with your actual Linux partition
ls /mnt                          # Confirm standard Linux directories are present
arch-chroot /mnt                 # Arch-based only
```

Then fix the configs:

1. Edit `/etc/default/grub` → clean `GRUB_CMDLINE_LINUX_DEFAULT` back to defaults
2. Edit `/etc/mkinitcpio.conf` → remove everything from `MODULES=(...)`
3. Regenerate GRUB config and initramfs:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo mkinitcpio -P
```

4. Reboot — this fixes ~90% of cases.

---

## Bibliography

| Resource | Link |
|---|---|
| Arch Wiki — PCI Passthrough via OVMF | https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF |
| GPU PCI Passthrough on Arch (moroz.cc) | https://blog.moroz.cc/post/gpu-pci-passthrough-to-windows-kvm-on-arch-linux/ |
| KVM/QEMU Install Guide (moroz.cc) | https://blog.moroz.cc/post/how-to-install-kvm-on-arch-linux/ |
| Proxmox PCI Passthrough | https://pve.proxmox.com/wiki/PCI_Passthrough |
| VFIO Kernel Documentation | https://docs.kernel.org/driver-api/vfio.html |
| Free AI assistant | https://chat.qwen.ai/ |
| Paid AI assistant | https://claude.ai/ |
## Authors

- [@Pocee](https://www.github.com/Pocee)


### Proxmox Setup for passthrough
**Steps Run on the host: **

Update Grub File
`nano /etc/default/grub`

Change Line in grub
Changed `GRUB_CMDLINE_LINUX_DEFAULT="quiet"` to `GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"`

Update the grub file
`update-grub`

nano /etc/modules

add these lines:
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd

echo "options vfio_iommu_type1 allow_unsafe_interrupts=1" > /etc/modprobe.d/iommu_unsafe_interrupts.conf
echo "options kvm ignore_msrs=1" > /etc/modprobe.d/kvm.conf

echo "blacklist radeon" >> /etc/modprobe.d/blacklist.conf
echo "blacklist nouveau" >> /etc/modprobe.d/blacklist.conf
echo "blacklist nvidia" >> /etc/modprobe.d/blacklist.conf

lspci -v

ID Number of GPU: 
01:00.0 VGA compatible controller: NVIDIA Corporation GP107GL [Quadro P620] (rev a1) (prog-if 00 [VGA controller])

lspci -n -s 01:00

01:00.0 0300: 10de:1cb6 (rev a1)
01:00.1 0403: 10de:0fb9 (rev a1)

echo "options vfio-pci ids=10de:1cb6,10de:0fb9 disable_vga=1"> /etc/modprobe.d/vfio.conf

update-initramfs -u

reset

Link of steps: https://www.reddit.com/r/homelab/comments/b5xpua/the_ultimate_beginners_guide_to_gpu_passthrough/ 

Steps Run on the Jellyfin Server:
Add a PCI device to the Jellyfin server in Hardware. 
Check All Functions.

nano /etc/modprobe.d/blacklist.conf

Add "blacklist nouveau"

update-initramfs -u

#Check Drivers
ubuntu-drivers devices

#Install NVIDIA Drivers
sudo ubuntu-drivers install

******REBOOT******

#Check that driver is installed
nvidia-smi




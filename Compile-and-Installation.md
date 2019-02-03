1. Download Kernel Sources

`git clone https://github.com/IvanKowalsky/LinuxTypeZ`
`make nconfig`

2. Configure Linux Kernel (Configuration Suitable For the Subject CPUs already applied)

`make nconfig`

3. Generate bzImage:

`make -j<number of Workers> bzImage`

4. Generate Kernel Modules:

`make -j<number of Workers> modules`

5. Create a WorkDir:

`mkdir ../Package`

`mkdir -P ../Package/usr/lib/modules`

`mkdir -p ../Package/etc/udev/rules.d/`

`mkdir ../Package/boot`

6. Copy Generated Compiled Data to WorkDir
Optional Set your preferred name depending by your distro.

`cp arch/x86/boot/bzImage ../Package/boot/vmlinuz-linux`

`cp 90-dirty-flash.rules ../Package/etc/udev/rules.d/`

`make INSTALL_MOD_PATH=../Package/usr modules_install`

Your Compiled files are all set to ../Package Directory.

`cd ../Package`

In Order to install the kernel on your current system use make modules install from the Kernel Sources Directory and copy bzImage to your /boot Directory, or prepare the Compiled Files based on your Distro Package Manager.

BootLoader reconfiguration required after these actions.
For Arch Linux Default Grub use:

`grub-mkconfig -o /boot/grub/grub.cfg`


https://github.com/IvanKowalsky/LinuxTypeZ/wiki/Compile-and-Installation

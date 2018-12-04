## Change Your Lifestyle
* Ensure that it is possible to restore to your current development state with frequent `git commit`s and data backups via `rsync` (rsync usage documentation TBA).
* Avoid pre-production releases as much as possible in order to achieve greatest stability.
* Treat the environment and all data on the Jetson TX2 as a development environment, and accept the potential of data loss as a fact of life.

## Procedures
### Unboxing and preparing I/O
* Unboxing
    * 1x NVIDIA Jetson TX2 Developer Kit carrier board, with
        * 1x Jetson TX2 Module with fan and heatsink
        * 1x Jetson Camera Module (5 MP Fixed Focus MIPI CSI Camera)
        * 1x polycarbonate backplate with standoffs
    * 2x Wi-Fi Antennas
    * 1x Power Cable (IEC 60320-C13)
    * 1x Power Supply (line AC to 19VDC at 4.74A, 90W max)
    * 1x USB Micro-B to USB A cable (needed to update the system image via JetPack)
    * 1x USB Micro-B to Female USB A cable (not used)
* Additional peripheral components for I/O
    * 1x HDMI cable and display
    * 1x Keyboard and mouse
    * 1x USB hub

### First-time powering on
1. Plug in peripherals
2. Plug in power
3. Press and hold power button (labeled **POWER BTN**) until indicator LEDs illuminate, then release 
4. Toggle the keyboard's NumLock/CapsLock/ScrollLock key until the indicator illuminates
5. At this point, if the HDMI display does *not* show text, disconnect and reconnect the HDMI cable. 
    * If the display still does not show text, the system may be dead.
    * If this does happen for the display you are using, it is likely to happen at every power-on.
6. You should now be in TTY1. Follow the instructions listed
    * `cd NVIDIA-INSTALLER`
    * `sudo ./installer.sh`
7. Restart the system via Ctrl-Alt-Del

### Get the system image ready for development
#### Update to the latest production release Linux for Tegra (L4T) via JetPack 
Reference: [Jetson Software](https://developer.nvidia.com/embedded/develop/software)
* [JetPack 3.3](https://developer.nvidia.com/embedded/downloads#?search=jetpack%203.3)
    * What this is:

**NVIDIA** JetPack SDK is the most comprehensive solution for building AI applications. Use the JetPack installer to flash your Jetson Developer Kit with the latest OS image, to install developer tools for both the host PC and Developer Kit, and to install the libraries and APIs, samples, and documentation needed to jumpstart your development environment.
* [Linux for Tegra 28.2.1](https://developer.nvidia.com/embedded/linux-tegra-r2821), included in JetPack 3.3
    * What this is: 

**NVIDIA** L4T provides the Linux kernel, bootloader, NVIDIA drivers, flashing utilities, sample filesystem, and more for the Jetson platform.

* Placing Jetson TX2 in Force USB Recovery Mode (necessary to flash OS image from JetPack onto TX2)
    1. Power down the device. If connected, remove the AC adapter from the device. The device **MUST** be powered **OFF**, not in a suspend or sleep state.
    2. Connect the Micro-B plug on the USB cable to the Recovery (USB Micro-B) Port on the device (labeled **USB0**) and the other end to an available USB port on the host PC.
    3. Connect the power adapter to the device.
    4. Starting with the system powered off, press and release the power button (labeled **POWER BTN**); press and hold the recovery force button (labeled **REC**); while depressing the recovery force button, press and release the reset button (labeled **RST**); wait two seconds and release the recovery force button.
        * Note: When in Force USB Recovery Mode, the system will not boot up (nothing appears on display or serial port).
    * After successfully updating the system software and restarting your Developer Kit, the system continues through the boot up process.

#### Updates and install initial packages
1. [buildOpenCVTX2](https://github.com/ntwong0/buildOpenCVTX2)
2. [YOLO-darknet-on-Jetson-TX2](https://github.com/ntwong0/YOLO-darknet-on-Jetson-TX2#yolov3-on-jetson-tx2-last-update)
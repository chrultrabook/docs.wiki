To convert your machine from Google's firmware and ChromeOS to Coreboot and AltOS (Linux/Windows), you will need to perform the following steps:

1. [Enable developer mode](https://chromium.googlesource.com/chromiumos/docs/+/HEAD/developer_mode.md)
2. Boot into ChromeOS with battery disconnected* 
3. Run [MrChromebox's firmware utility](https://mrchromebox.tech/#fwscript) script.
4. **Do not use RW_LEGACY**. Dual-booting is generally buggy and will cause you issues in a long run. You want to flash full coreboot build for best experience, **Windows will never run on RWL**. (Note the only exception here is AMD Ryzen where RW_LEGACY is required)
5. Make sure to create firmware backup and store it in safe place, reverting to stock without backup is very difficult.
6. Power the machine down and boot it back up. It can take up to a minute for display to come up on first POST.
7. Proceed with installing the OS just like you would on any other x86_64 UEFI machine. For Windows-specific instructions, check [CoolStar's guide](https://coolstar.org/chromebook/windows-install.html).


* To boot the machine without internal battery plugged in, your USB-C PD charger needs to support 15V mode.
* You need SuzyQable to disable SPI Write Protect on AlderLake.
* On JasperLake you need to bridge jumper on the motherboard instead.
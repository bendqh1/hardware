# External GPU Setup

## 1. Hardware configuration

* **Laptop:** Dell Latitude 5580
* **CPU:** Intel Core i7 7820HQ
* **RAM:** 32GB DDR4 dual channel (BUS-4000)
* **Operating system:** Windows 11 Home Version	10.0.26200 Build 26200
* **Integrated GPU:** Intel HD Graphics 630
* **Internal GPU:** NVIDIA GeForce 940MX
* **eGPU adapter:** ADT-UT3G V1.6 (without a USB-A port accessible on the board)
* **eGPU:** NVIDIA GeForce GTX 1660 SUPER
* **eGPU power supply:** GIGABYTE P550SS ICE
* **Connection:** Thunderbolt 3, directly to laptop
* **External monitor:** Connected for second-screen-only output

Don't assume any problem with the hardware.

## 2. BIOS information

* According to `msinfo32` BIOS Version/Date is `Dell Inc. 1.39.0, 11/6/2024`.

### 2.1 General > Advanced Boot Options

* Enable Legacy Option ROMs: Disabled (not enabled).

### 2.2 System Configuration > Thunderbolt Adapter Configuration

* Thunderbolt Technology Support: Enabled
* Thunderbolt Adapter Boot Support: Enabled
* Thunderbolt Adapter Pre Boot Modules: Enabled
* PCIe Tunneling: NO SUCH OPTION (the lack of a BIOS option does not automatically mean that the functionality is absent).

#### 2.2.1 Notes

It is indicated from the following PowerShell output that tunneling is taking place (whilst all three parts are working):

```
PCI Express Upstream Switch Port
PCI Express Downstream Switch Port
```

### 2.3 System Configuration > USB Configuration

* USB Boot Support: Enabled
* External USB Ports: Enabled

### 2.4 Security > Secure Boot

* Secure Boot Enable: Enabled

### 2.5 POST Behavior

Fastboot: Through

### 2.6 Virtualization Support

* Intel Virtualization Technology: Enabled
* VT for Direct I/O (VT-d): Enabled

## Thunderbolt version

- Intel Thunderbolt firmware version **46.00**.
- Thunderbolt Control Center version **1.41.1379.0_A18_01**.

When I try to upgrade my Thunderbolt firmware with `Intel_TBT3_FW_UPDATE_NVM46_5M8N1_A08_4.46.135.011.exe` I get the following error:

> This program does not contain a valid System Thunderbolt™ Firmware Payload.
(or alternatively)
> > This program does not contain a valid System Thunderbolt Firmware Paylode.

## eGPU installation

1. Verified the GTX 1660 SUPER was seated on the ADT-UT3G PCIe slot and firmly connected to it.
1. Connected the PSU's 24-pin ATX cable to the ADT-UT3G.
1. Connected the PSU's PCIe 8-pin cable to the GTX 1660 SUPER.
1. Connected the PSU to an electrical socket.
1. Turned On the PSU.
1. Turned On the ADT-UT3G switch.
1. Observed two Red lights and three Green lights the ADT-UT3G board.

## eGPU configuration

1. Connected the Thunderbolt cable directly to the laptop.
1. The PSU fan and both GPU fans started spinning.
1. The laptop produced the normal Thunderbolt connection piano-like sound without disconnecting.
1. The two Red lights turned Off and I remain with only Green lights turned On.
1. Opened Thunderbolt Control Center.
1. Selected **Always connect**.
1. Clicked **OK**.
1. The window closed; there was a freeze for a few seconds but it passed and now I can use the laptop regularly.
1. Device Manager > System Devices > Thunderbolt(TM) Controller - 15D9 (no errors - it is noted "This device is working properly).
1. Device Manager > View > Devices by connection > two hidden HSA Thunderbolt connections and two hidden Toast Thunderbolt connections.
1. Device Manager > View > Devices by connection > I didn't find PCI Express Downstream Switch Port (Intel 15DA).
1. Disabling and uninstalling 940MX doesn't change anything as it would comeback after any Windows restart, hence, I will not disable and/or uninstall it.
1. In the Intel Thunderbolt controller software, under Attached devices, the docking station appears connected via Port 1 and that's it, no further special data appears.

## Thunderbolt Control Center data

* Application version: 1.0.37.0
* Controller driver version: 1.41.1379.0
* Thunderbolt controller 1 is Thunderbolt 3 (15D9)
* Thunderbolt controller number of ports: 1
* Thunderbolt controller security: No security (SL0)
* NVM Firmware version: 46.0

## Intel Management Engine Components investigation

Repair completed without an error. The version is up to date.

Intel chipset version is `10.1.19949.8616 (AO0) 09/09/2024.

No indication of Intel chipset / firmware miscommunication.

## Further findings

1. Power options already set to "High performance" rather than on "Balanced (recommended)".
1. Scanning driver packages with `pnputil /scan-devices` was completed without any results.
1. No documented indication that BIOS 1.39.0 fixes or causes external GPU PCIe enumeration problems.
1. At **ACPI x64-based PC > Microsoft ACPI-Compliant System > PCI Express Root Complex** I didn't find **NVIDIA GeForce GTX 1660 SUPER**.

## Guide me how to solve my problem below

* Any answer should be very short.
* Don't waffle.
* Don't lose track.
* Avoid repetitions.
* Don't list facts, rather, go directly to the steps of achieving solution.
* Reply only with one step at a time.
* Don't ask me to confirm any of the data given above, rather, if you have any constructive comment about it, give it, but if you don't just go forward to the next step in solving this.

All physical connections are fine; don't tell me to disconnect or reconnect anything physically; I will not turn Off and On the PSU or the eGPU.

Device Manager > Action > Scan for hardware changes - doesn't change anything; it's similar to restarting the computer and then repeating the above process so I won't do that.

Internalize well that before anytime I am going to shut down or restart, the Thunderbolt cable won't be connected to my laptop; so no need to tell me to unplug it.

## My problem

Device Manager > View > Show hidden devices - NVIDIA GeForce GTX 1660 SUPER appears hidden and isn't recognized by NVIDIA driver installation program.

In Device Manager, under the hidden `GeForce GTX 1660 SUPER`, I get:

> Currently, this hardware device is not connected to the computer. (Code 45)
>
> To fix this problem, reconnect this hardware device to the computer.

Furthermore, after approving the eGPU to **Always connect**, if I restart my PC --- Windows won't even boot (with no apparent error on the Black Screen of Death).

## Further Windows debugging

### Check for PCIe errors in Event Viewer → Windows Logs → System.

No relevant finding besides, MAYBE:

3. : The embedded controller (EC) did not respond within the specified timeout period.
	This may indicate that there is an error in the EC hardware or firmware or that the BIOS is accessing the EC incorrectly. 
		You should check with your computer manufacturer for an upgraded BIOS. In some situations, this error may cause the computer to function incorrectly. (APPEARS TWICE).

##  Commands and their indications

## PowerShell commands executed and results

1. Check NVIDIA PCI devices

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'PCI\\VEN_10DE'
} | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize
```

Output: Only NVIDIA GeForce 940MX detected, Status `Error`.

2. List PCI devices

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -like 'PCI\*'
} | Format-Table Status, FriendlyName, InstanceId -AutoSize
```

Output:

- Thunderbolt Controller 15D9: `OK`.
- Intel PCIe Root Ports: `OK`.
- PCI Express Upstream Switch Port: `OK`.
- Three PCI Express Downstream Switch Ports: `OK`.
- NVIDIA GeForce 940MX: `Error`.
- GTX 1660 SUPER: Absent.

3. Check Thunderbolt and PCIe switch entries

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.FriendlyName -match 'PCI Express|Thunderbolt'
} | Format-Table Status, FriendlyName, InstanceId -AutoSize
```

Output:

- Thunderbolt Controller 15D9: `OK`.
- PCI Express Upstream Switch Port: `OK`.
- Three PCI Express Downstream Switch Ports: `OK`.
- GTX 1660 SUPER: Absent.

4. Check ADT-UT3G bridge vendor ID

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'PCI\\VEN_1B21'
}
```

Output: No results.

5. Identify PCIe switch hardware IDs

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.FriendlyName -match 'Upstream Switch|Downstream Switch'
} | ForEach-Object {
    Get-PnpDeviceProperty -InstanceId $_.InstanceId -KeyName DEVPKEY_Device_HardwareIds
}
```

Output:

- Four PCIe switch entries.
- Hardware IDs begin with `PCI\VEN_8086&DEV_15DA`.
- Intel vendor ID `8086`, device ID `15DA`.

6. Check NVIDIA devices again

powershell

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'VEN_10DE'
} | Format-Table Status, FriendlyName, InstanceId -AutoSize
```

Output:

text

```text
Status  FriendlyName
Error   NVIDIA GeForce 940MX
```

GTX 1660 SUPER absent.

7. Check Thunderbolt firmware

Thunderbolt Control Center → About.

Output: NVM firmware version `46.0`.

Overall finding: Thunderbolt PCIe switch infrastructure is detected, but Windows does not enumerate the external GTX 1660 SUPER.

### Further commands show the following

* All three downstream ports belong to the Thunderbolt PCIe switch.
* The upstream switch connects to Intel Root Port A114.
* The PCIe switch infrastructure is enumerated.
* The GTX 1660 SUPER is absent from the PCIe hierarchy.

Conclusion: Windows is not receiving the external GPU as a PCIe endpoint.

## Milestone 1

While all three parts are working, I have tried to run the executable of `ASM246xMPTool_v1.0.5.4` which is named `ASM246xMPTool.exe` but it immediately made my computer completely frozen; nothing moves.

I have shut down the laptop, removed the Thunderbolt cable, and then opened `ASM246xMPTool.exe` again, this time without the three parts working --- and there was no freeze.

From screenshots I took; no apparent difference between the windows was detected. Anyway, this tool won't help me.

We probably need to do a complete Dell BIOS upgrade or Intel BIOS upgrade, one that includes the Intel Firmware that I have failed to install above (`This program does not contain a valid System Thunderbolt™ Firmware Paylode`).

## Milestone 2

`Intel Thunderbolt Firmware 4.46.155.001 — Dell package 255NC` installed successfully.

## Notes

* Registry doesn't have anything to do with it.
* DISM /Online /Cleanup-Image /RestoreHealth tool doesn't have anything to do with it; don't mention it.
* I don't have another docking station and can't afford buying another one; don't suggest to use another one.
* There is no reason to check if Thunderbolt works from PowerShell because it clearly works from the Thunderbolt Control Center.
* OEM means Original Equipment Manufacturer. The OEM here is Dell, not Intel/Apple that developed Thunderbolt together. There is no reason to email Intel about this as they will send me to Dell.
* An email has been sent to the technical support of ADT-Link but they have yet to have responded.

## The NVIDIA error, for documentation purposes

> **NVIDIA installer cannot continue**
>
> The NVIDIA graphics driver is not compatible with your device. The correct driver can be downloaded from nvidia.com/driver by selecting the correct product information.
>
> **This graphics driver could not find compatible graphics hardware.**

This error is no longer relevant as support for Windows 11 was not established.

## My request

Guide me, with very short answers, step by step, how to proceed in solving my problem.

The last thing left to try is to test on a Ubuntu boot. If it works there, then it's not a hardware problem but an OS-compatibility problem.

I have a burned Ubuntu 26.4.1 ISO ready to be booted; instruct me what to do !

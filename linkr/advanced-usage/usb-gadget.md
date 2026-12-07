---
sidebar_position: 4
doc_kind: page
title: "Customize USB Devices"
description: "Customize Radxa Linkr's USB device names, identifiers, and functions, and learn how to apply settings and use virtual storage and audio."
locale: en
product: linkr
task_type: config
last_verified: 2026-12-07
source_of_truth: local
---

# Customize USB Devices

USB Gadget lets Radxa Linkr provide USB keyboards, mice, audio, and storage to the controlled device. You can change the manufacturer, product name, and USB identifiers reported to that device, and choose which functions to enable.

## Prerequisites

- Sign in to Linkr's web interface and check that **Advanced Settings → USB gadget** is available. If this entry is missing, check whether your firmware supports the feature.
- Connect Linkr's **USB-C device port** to the controlled device with a data-capable USB cable. See [Hardware Interfaces](../getting-started/hardware-interface.md) for the port location.
- Record any settings you want to keep, and stop playback, recording, or other operations using the virtual sound card.
- If an image is mounted, stop access and safely remove it on the controlled device, then unmount it in Linkr's web interface. Confirm that Linkr shows **No media inserted** before changing the USB configuration.

:::warning Keep Linkr powered during application

Applying the configuration briefly disconnects USB and causes the controlled device to recognize it again. Keyboard, mouse, clipboard, audio, and video may pause. The USB-C device port can also supply power to Linkr. Keep the cable connected and maintain power; do not unplug it to end the operation.

:::

## Available Settings

### Device Names and Identifiers

| Setting | Purpose and requirements |
| --- | --- |
| Manufacturer | The USB manufacturer name reported to the controlled device, for example `Radxa`. |
| Product | The USB product name reported to the controlled device, for example `Linkr USB`. |
| Vendor ID (VID) | The USB vendor identifier. Enter 1–4 hexadecimal digits, optionally prefixed with `0x`, for example `0x1d6b`. |
| Product ID (PID) | The USB product identifier. Use the same format as the VID, for example `0x0104`. |

Manufacturer and product names must not be empty, consist only of whitespace, or contain control characters. Each name can contain up to 126 UTF-8 bytes. Some characters use multiple bytes, so the limit may be fewer than 126 characters.

These names identify the USB device to the controlled device. They do not change Linkr's management name or address. The controlled device's device manager may display a generic name supplied by the driver; check the device properties for product information and VID/PID.

You can usually keep the existing VID/PID. Changing them may cause the controlled device to recognize a new device. Tools such as Linkrd that filter by VID/PID may also need their filters updated. The USB serial number cannot be customized.

### Function Switches

| Function | Purpose |
| --- | --- |
| USB keyboard | Sends keyboard input to the controlled device. |
| Absolute mouse | Positions the pointer using absolute coordinates. |
| Relative mouse | Moves the pointer using relative movement. |
| ACM clipboard serial port | Provides the USB channel for Linkrd clipboard sync. The plugin and program on the controlled device must also be installed and enabled; see [Linkrd Clipboard Sync](../plugins/linkrd.md). |
| UAC1 virtual sound card | Provides a USB audio device so sound from the controlled device can be sent to the browser. |
| Virtual CD-ROM and disk | Provides USB storage for inserting ISO and IMG images. |
| NCM networking (unsupported) | Currently unavailable and cannot be enabled. |

Enable only the functions you need. Disabling a keyboard or mouse function makes that USB input function unavailable. Disabling all functions and applying the configuration turns off USB Gadget; you can enable it again through the web interface over the network.

## Edit, Save, and Apply

1. Open **Advanced Settings → USB gadget**. Under **Current device**, review the names, functions, and connection status currently in use.
2. Click **Edit USB configuration**, then change the names, VID/PID, and function switches.
3. Click **Save configuration**. **Saved, pending application** means the settings are saved, but the controlled device still uses the previous USB configuration.
4. Confirm that all images have been unmounted, then click **Apply saved configuration**.
5. Read the impact notice, select **I understand the impact and confirm**, and confirm the operation.
6. Wait for the background operation to finish, then check **Current device** and what the controlled device has recognized.

:::tip Drafts, saving, and applying

- **Editing** changes only the draft on the current page.
- **Save configuration** saves settings for later application without switching USB.
- **Apply saved configuration** switches USB to the saved settings and briefly interrupts the USB connection.
- **Keep draft and close** temporarily closes the editor without saving. Do not rely on the draft surviving a full page reload.
- **Discard and reload** discards unsaved edits and reads the device settings again.

If you have unsaved edits, save them or discard and reload before applying the saved configuration.

:::

### Verify the Configuration

**Configuration applied** means Linkr has completed the local configuration. You still need to check recognition by the controlled device and service recovery:

1. Under **Current device**, check the names, VID/PID, and functions actually enabled.
2. If USB functions are enabled and the controlled device is connected, check for **Enumerated by host**.
3. Try the functions you need, such as typing, moving the pointer, playing sound, or reading an image.

**Saved configuration matches local layout** means only that the saved settings match the current local configuration. It does not confirm that every function has been tested successfully on the controlled device.

## Use Virtual CD-ROM and Disk

1. Enable **Virtual CD-ROM and disk** in the USB configuration, then save and apply.
2. Open **Virtual Devices → Virtual Disk** and click **Add** to upload an `.iso` or `.img` image. Check that Linkr has enough free storage before uploading.
3. Click **Mount** for the image, then open the newly recognized USB storage device on the controlled device.

ISO images are provided as read-only CD-ROMs, while IMG images are provided as disks. Only one image can be mounted at a time. Unmount the current image before switching to another.

### Unmount an Image or Change the USB Configuration Again

1. On the controlled device, stop access, close programs using the medium, and release it using the operating system's eject or safely remove function.
2. In Linkr's **Virtual Disk** list, click **Unmount** for the mounted image, or click **Safely eject media** on the USB gadget page.
3. Confirm that Linkr shows **No media inserted** before mounting another image or applying a new USB configuration.

:::warning Media in use cannot be forcibly reclaimed

Unmounting through the web interface respects the controlled device's media lock. If the controlled device prevents ejection, close the programs using the medium on that device and try again. There is currently no option to force ejection or reconfiguration.

A missing drive letter, a closed file window, or an eject action on the controlled device does not replace checking for **No media inserted** in Linkr. Do not restart or power off to bypass this protection, as pending writes may be lost.

:::

## Use the Virtual Sound Card

1. Enable **UAC1 virtual sound card** in the USB configuration, then save and apply.
2. In the controlled device's sound settings, select the newly recognized USB sound card as the audio output device.
3. In Linkr's web interface, use a video mode that supports device audio, such as H.264. Play sound on the controlled device and check that it plays in the browser. MJPEG mode does not support device audio.

The **Manage USB in advanced settings** button under **Virtual Devices → Virtual Sound Card** opens the USB configuration directly. Enabling UAC1 provides the USB sound card. You must still select it as the controlled device's audio output and use a video mode that supports device audio; it does not enable two-way voice communication.

If the browser shows **Audio playback paused**, click **Play audio** to allow playback. Also check that the browser tab and the controlling computer's system volume are not muted.

## Restore Built-in Defaults

1. On the **USB gadget** page, click **Load defaults into draft**.
2. Review the settings and click **Save configuration**.
3. Unmount all images, then click **Apply saved configuration** and confirm.

The built-in defaults use manufacturer `Radxa`, product `Radxa Linkr USB Gadget`, VID `0x1d6b`, and PID `0x0104`, with only the USB keyboard, absolute mouse, and relative mouse enabled. ACM, virtual audio, and virtual storage are disabled by default. Enable and apply them again if you need them.

## Status Messages and Troubleshooting

| Message | Meaning and action |
| --- | --- |
| Saved, pending application | The settings are saved, but USB has not switched. Click **Apply saved configuration**. |
| Releasing devices / Configuring devices / Resuming resource consumers | USB is being switched in the background. Wait for the operation to finish. |
| Configuration applied / Local layout ready | Linkr has completed the local configuration. Check recognition by the controlled device and actual functionality. |
| Enumerated by host | The controlled device has completed USB enumeration. Check that the functions you need work. |
| Waiting for services | Local configuration may be complete, but services such as keyboard, mouse, or audio are not yet ready. Wait and refresh. Export logs if they do not recover. |
| USB functions disabled | All functions are off. Enable the functions you need, then save and apply. |
| Observe only; ownership unconfirmed | Ownership of the current layout has not been confirmed. Refresh and check the firmware and device status. Contact support if it does not recover; avoid repeatedly adopting the layout. |
| Partially degraded / USB manager error | Follow the error message to check the connection, media, and services. Refresh and check the actual configuration. Export logs if the problem persists. |

### Does a Yellow USB Warning Mean Application Failed?

Not necessarily. A warning means some capabilities or observations cannot be confirmed. Assess it together with the **Background operation** result, recognition by the controlled device, and actual functionality.

For example, the current firmware cannot query reserved USB endpoint and FIFO capacity through the standard interface, so it reports a warning. This does not mean capacity is exhausted or, by itself, that application failed. If the functions work, you can keep the current configuration. If there is also an error or a function does not work, keep a screenshot and export the logs.

### The Apply Button Is Unavailable

Check for unsaved edits, mounted images, a background operation in progress, or a status refresh that has not succeeded. Save or unmount as needed, wait for the current operation to finish, then try again. Avoid repeatedly applying settings while the state is unknown.

### Application Times Out or the Webpage Disconnects

Reopen the management page and click **Refresh**. Check the existing background operation and **Current device**. A request timeout does not necessarily mean the background operation has stopped, so do not immediately apply again. If the problem persists, record the time, operation ID, and error message, then export logs from **About → Log** for support.

### The Controlled Device Still Shows the Old Name

Confirm that you have **saved and applied** the configuration, then check the USB device properties on the controlled device. The operating system may cache the old name or show a generic driver name. Rescan devices on the controlled device if needed. Keep Linkr powered; do not unplug the USB cable if it also supplies power.

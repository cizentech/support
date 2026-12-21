# macOS

The MIG Grabber SDK supports USB image capture with **MIG-S2** and **MIG-S3** on **Apple silicon Macs running macOS 13 or later**.

## Requirements

- MIG-S2 or MIG-S3 connected to the Mac over USB
- MIG Grabber SDK 1.0.4.285 for macOS arm64
- A camera configuration file that matches the camera, deserializer, and video format

The SDK package includes libusb, which uses macOS IOKit to access the grabber. No separate USB driver, DriverKit extension, or Homebrew libusb installation is required.

## Install and connect

1. [Contact technical support](Technical_Support.md) for the macOS SDK package and the sample for your model. The 1.0.4.285 installer is an unsigned test package.
2. Install the SDK. The shared library is available at `/usr/local/lib/libmigGrabber.dylib`.
3. Connect the grabber over USB. If macOS asks whether to allow the accessory, choose **Allow**. See [Apple's USB accessory instructions](https://support.apple.com/en-us/102282).
4. Use the SDK sample for your model and load the matching camera configuration file. See the [MIG Grabber SDK reference](MIG_Grabber_SDK.md) for API usage.

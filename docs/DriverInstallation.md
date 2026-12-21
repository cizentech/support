# Driver Installation

Check the model label before selecting a package. See [Downloads](Downloads.md) for the available package names and platform labels.

For MIG-S2 and MIG-S3 on Apple silicon Macs, see [macOS SDK setup](macOS.md).

## Before installation

The Windows packages below target Windows 10 x64 for MIG-S2 and Windows 11 x64 for MIG-S6. Confirm compatibility with support for other Windows versions or board revisions.

1. Record your board model, hardware revision and Windows version/architecture.
2. Install the required Visual C++ runtime, then follow the instructions for your model.
3. Check Device Manager for the board and any warning symbols after installation.
4. Open [CameraMaster](CameraMaster.md) and check the grabber connection status.

If installation fails, record the Device Manager error code and follow [Troubleshooting](Troubleshooting.md).

## Visual C++ Redistributable for Visual Studio 2015\~2022

Install “[Visual C++ Redistributable for Visual Studio 2015\~2022](https://cizentech-my.sharepoint.com/:u:/p/mason/EVMhVvG3-CtCtEEtHW4ev9wB4d4AobfjBobrFZFd4BxH6Q?e=UaIyb8)”

![CameraMaster startup error: mfc140u.dll was not found](media/70eb88e47bb059134f04525161478117.png)

## MIG-S2 Driver Installation

[Install the MIG_Driver_win10_x64 package](https://cizentech-my.sharepoint.com/:u:/p/mason/Ed_I9q-3fPpAj6ca6SkHVgQBklY5Z7CpYuXBG8GC3qJv5g?e=32tdgL)

[Install the MIG_Driver_Signed_win10_x64 package](https://cizentech-my.sharepoint.com/:u:/p/mason/IQC4hKMwUkK8RqKFQMzbpdFLAbJAgNGdMvui6NOEu65JURM?e=oVpVPX)

![MIG-S2 driver installation — step 1](media/24f7ac826006a1f50233abfc07da21e9.png)

![MIG-S2 driver installation — step 2](media/d510c68c255d79152026d3434cc52ab7.png)

![Windows successfully installed the MIG-S2 driver](media/mig-s2-driver-installation-success.png)

![MIG-S2 listed under Universal Serial Bus controllers in Device Manager](media/mig-s2-device-manager.png)

## MIG-S3 Driver Installation

For Windows installation instructions, contact [technical support](Technical_Support.md) with the MIG-S3 board revision and Windows version. Do not substitute the S2 or S6 package without confirmation.

## MIG-S6 Driver Installation

[Install the S6_Driver_Signed_win11_x64 package](https://cizentech-my.sharepoint.com/:u:/p/mason/IQAvZQfTaaUNTLHvePlmjaTjAd8dc5pLS7XSk_eVYMrhqNA?e=ijWFbp)

![MIG-S6 driver update and installation result](media/297dd6bf502f2d5f1ab0f82cff60fd99.png)

## Board ID Configuration — MIG Grabber ID

Use **MIG Grabber ID** to change the selected board's ID. The serial number (**SN**) is read-only and is preserved when the board ID is changed.

[Download MIG Grabber ID — 20261216a (ZIP)](https://cizentech-my.sharepoint.com/:u:/r/personal/mason_cizentech_com/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fmason%5Fcizentech%5Fcom%2FDocuments%2F%EC%99%B8%EB%B6%80%EA%B3%B5%EC%9C%A0%2FMIG%5FGrabber%5FID%2D%2Dv1%2D%2D20261216a%2Ezip&parent=%2Fpersonal%2Fmason%5Fcizentech%5Fcom%2FDocuments%2F%EC%99%B8%EB%B6%80%EA%B3%B5%EC%9C%A0&share=cQrR8gi4x9sEQKwZ6JvDaSxXEgUDHM4m0abkO%5FKdaw1aJKWc8Q)

1. Install the driver for your board, download and extract the ZIP, then open **MIG Grabber ID**.
2. Select the board model in **Device Type** and click **Refresh Devices**.
3. Select the target device in the list. Check **Current ID**, **SN (Read-only)** and **Status** to identify the correct board.
4. Enter the desired **New ID (0–255)** and click **Set Board ID**. Only the selected device's ID is changed.
5. Click **Refresh Devices** again and check the board's **Current ID** and status.

The example below shows an S2 device. If your model is not available or the device cannot be read, contact [technical support](Technical_Support.md) with the model, SN and displayed status.

![MIG Grabber ID showing device selection, read-only serial number and New ID setting](media/mig-grabber-id.png)

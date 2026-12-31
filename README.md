# MiniAiLive Face SDK for iOS

Thank you for choosing MiniAi.Live. This guide explains how to set up the sample app, request your license and run the app on your iPhone. If you need help at any step, please write to us at [info@miniai.live](mailto:info@miniai.live).

**Version:** 3.0.0

- [ ] Download the [Latest Full Code SDK (recommended)](https://drive.google.com/file/d/1oONv5GKlmIeXlVQI_DkkPd5N6RGz3l3o/view?usp=sharing).

## Quick start

1. Open the project in Xcode and set your own **Bundle Identifier**.
2. Email your Bundle Identifier to **info@miniai.live**.
3. Paste the license key we send you into `BuiltInLicense.swift`.
4. Run the app on your iPhone.

Each step is explained below.

## Features

| Feature | What it does |
|---|---|
| Enrolled People | Adds and manages the people the app can recognize |
| Face Recognition | Finds who is in front of the live camera |
| Liveness Detection | Checks for a real person rather than a photo or screen |
| Face Attributes | Estimates age, gender, emotion, mask, head pose and more |
| Settings | Shows your license status and device code, and lets you adjust the scores |

Recognition, attributes and liveness also work with a photo from the gallery. Faces are analyzed on the device, and the sample app does not upload them.

## What you need

- A Mac with Xcode. Please use a version that supports the iOS version on your iPhone.
- An iPhone with iOS 15.1 or later, and a cable to connect it.
- An Apple Account. A free account is enough for testing on your own iPhone.
- A license key from MiniAi.Live.

The iOS Simulator requires a Mac with Apple silicon and does not provide a live camera. We recommend testing on a real iPhone.

## Screenshots
<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Main UI" src="https://github.com/user-attachments/assets/94dbfaeb-f645-4fa4-a44e-fbf7bdf6f030" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 2" src="https://github.com/user-attachments/assets/0ada23d1-9cb7-48a3-b05d-f5abf24bd4d2" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 3" src="https://github.com/user-attachments/assets/c00e9ab5-9d99-473f-9ca8-c42a804b7e0b" />
      </td>
    </tr>
    <tr>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Screenshot 4" src="https://github.com/user-attachments/assets/9cefebfa-ea57-4fb3-8240-bd4d1e1f6169" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="Liveness Check with Live Person Result" src="https://github.com/user-attachments/assets/1bcc9182-439e-468f-8fa5-24fee7f4a5e1" />
      </td>
      <td align="center" width="33%">
        <img width="100%" alt="MiniAiLive Face SDK Settings" src="https://github.com/user-attachments/assets/c6be007c-bbb7-42ac-8123-3e7c2a64fe58" />
      </td>
    </tr>
  </table>
</div>

## Step 1: Open the project

1. Unzip the project and move the folder to a convenient place on your Mac.
2. Double-click `Face-iOS.xcodeproj` to open it in Xcode.

Please keep `MiniAiLive.xcframework` in the same folder as `Face-iOS.xcodeproj`. The app needs it.

## Step 2: Set your Bundle Identifier

The Bundle Identifier is the unique name of your app. Your license is issued for this exact name, so please choose it before you request a license.

1. In Xcode, click the blue **Face-iOS** icon at the top of the file list.
2. Under **TARGETS**, click **Face-iOS**.
3. Open the **Signing & Capabilities** tab.
4. Select **Automatically manage signing**.
5. Next to **Team**, choose your own Apple Account or company team.
6. In **Bundle Identifier**, replace the current value with your own.

Example:

```text
com.yourcompany.faceapp
```

Please use only letters, numbers, hyphens and dots. The identifier must not already be in use by another developer.

## Step 3: Request your license

Please email your Bundle Identifier to **[info@miniai.live](mailto:info@miniai.live)**. You are welcome to use this template:

```text
To: info@miniai.live
Subject: iOS license request - [Your company name]

Dear MiniAi.Live team,

We would like to request a license for the MiniAiLive Face SDK for iOS.

Company name:       [Your company name]
Contact name:       [Your name]
Bundle Identifier:  [com.yourcompany.faceapp]
Features needed:    [Recognition / Liveness / Both]
Device code:        [Optional, starts with MAIMC.]

Thank you.

Kind regards,
[Your name]
```

Please copy the Bundle Identifier directly from Xcode to avoid spelling mistakes.

**Where to find the device code:** run the app once as described in Step 5, open **Settings** in the app and tap **Copy** next to **Device code**. The app opens without a license, but its face features stay locked. Including this code can help us prepare your license.

## Step 4: Add your license key

We will send you a license key that starts with `MAI1.`

1. In the Xcode file list, click **BuiltInLicense.swift**.
2. Replace the text between the quotation marks with your license key.
3. Press **Command + S** to save.

Before:

```swift
enum BuiltInLicense {
    static let key = "PASTE_YOUR_LICENSE_KEY_HERE"
}
```

After:

```swift
enum BuiltInLicense {
    static let key = "MAI1.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

Please check that:

- The whole key is on **one line**, with no spaces or line breaks.
- Both quotation marks `"` are still there.
- The Bundle Identifier in Xcode is the same one you sent us.

Please keep your license key private, and do not publish it in a public repository.

## Step 5: Run the app on your iPhone

1. Connect your iPhone to the Mac and unlock it. If asked, tap **Trust**.
2. On the iPhone, open **Settings > Privacy & Security > Developer Mode**, turn it on and restart. If you do not see it, keep the iPhone connected with Xcode open and look again.
3. In Xcode, select your iPhone at the top of the window.
4. Click the **Run** button (▶).
5. If the iPhone shows **Untrusted Developer**, open **Settings > General > VPN & Device Management**, tap your account and tap **Trust**. Then run the app again.
6. When the app asks to use the camera, tap **Allow**.

## Step 6: Check your license

Look at the label in the top-right corner of the app's home screen:

| Label | Meaning |
|---|---|
| **Ready** | Your license is active |
| **Starting** | The app is loading. Please wait a moment |
| **Not licensed** | The key is missing or was not accepted. Please see Troubleshooting |
| **Engine error** | The SDK could not start. Please contact us |

The app's **Settings** screen shows which features your license includes.

## Using the app

1. Open **Enrolled People** and tap **Enroll person**. Enter a name, then take a photo or choose one from the gallery.
2. Open **Face Recognition** and look at the camera. The scan starts by itself once your face is steady.
3. Open **Liveness Detection** or **Face Attributes** and look at the camera in the same way.

For the best results, use good light, face the camera and have only one person in view. Please ask people for their permission before you enroll or scan them.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Not licensed**, or the key was rejected | Check that the Bundle Identifier matches the one you sent us, and that the full key is on one line. If you changed the Bundle Identifier, please request a new key. |
| **No Account for Team** | Choose your own Team in **Signing & Capabilities**. |
| **Failed to register bundle identifier** | This identifier is already in use. Please choose another one **before** you request your license. |
| **Build input file cannot be found** | A project file is missing. Please unzip the original package again. |
| **No such module 'MiniAiLive'** | Check that `MiniAiLive.xcframework` is next to `Face-iOS.xcodeproj`. |
| **Developer Mode disabled** | Turn it on as described in Step 5. |
| **Camera access is off** | On the iPhone, open **Settings**, find **MiniAiLive** and allow **Camera**. |
| The app stops opening after 7 days | This is a limit of free Apple Accounts. Connect the iPhone and run the app from Xcode again. |

## For developers

Please see `docs.md` for the full list of SDK functions, result formats and error codes.

## Contact us

We are happy to help with licensing, setup and integration.

- **Email:** [info@miniai.live](mailto:info@miniai.live)
- **Website:** [https://miniai.live](https://miniai.live)
- **API:** [https://api-service.miniai.live/](https://api-service.miniai.live/)

When you report a problem, please include your Bundle Identifier, your iOS and Xcode versions, and a screenshot of the message. This helps us answer you sooner.

Thank you for working with MiniAi.Live.

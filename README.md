# Motion for Android — Double Chop Flashlight & Twist Camera

Chop twice to toggle the flashlight. Twist your wrist twice to open the camera. Motion brings these gesture shortcuts to Android 8+ phones with compatible motion sensors, even if your phone has no built-in gesture controls.

> [!CAUTION]
> **Motion 1.13 through 1.13.3 withdrawn.** Quick Wheel can block touchscreen input. Keep Motion Quick Wheel disabled in Accessibility. If touch is blocked, [start in Safe Mode](https://support.google.com/pixelphone/answer/2852139) and disable the service or uninstall Motion. Uninstalling clears settings. Android normally blocks downgrades.

> [!WARNING]
> **AI-generated software**
> OpenAI Codex generated Motion’s Android code under the project owner’s direction. The app may contain bugs. Gesture detection and battery use can vary by phone. Review each permission and grant only the access you need for the features you use.

## Screenshots

| Gesture controls | Flashlight calibration | Battery settings |
| :---: | :---: | :---: |
| [<img src="screenshots/gestures.png" width="260" alt="Fast flashlight and Quick capture with separate sensitivity sliders">](screenshots/gestures.png) | [<img src="screenshots/calibration.png" width="260" alt="Three rounds of double chop calibration for the flashlight">](screenshots/calibration.png) | [<img src="screenshots/battery.png" width="260" alt="Screen-off listening with an eight-second window and pocket protection">](screenshots/battery.png) |

Motion 1.12.3 on a Pixel 4 emulator running Android 13. Tap any screenshot to enlarge it.

[Download the latest Motion.apk](https://github.com/CrackedJudgement/Motion-Releases/releases/latest/download/Motion.apk) · [All releases](https://github.com/CrackedJudgement/Motion-Releases/releases)

## Android gestures and shortcuts

| Shortcut | How to use it |
| --- | --- |
| **Fast flashlight · Chop twice** | Chop twice to toggle the flashlight or torch. |
| **Quick capture · Twist to open camera** | Twist your wrist twice to launch the camera. Double twist again to flip between the selfie and rear cameras in Motion Camera. Lens switching varies with the phone’s camera app. |
| **Pick up to silence · Lift to vibrate** | Lift a resting phone during an incoming call to switch the ringer from sound to vibrate. |
| **Flip to silence · Do Not Disturb** | Turn the phone face down for alarms-only mode. Lift it to leave that mode. Requires Do Not Disturb access. |
| **Rock to open calculator** | Tilt the top of the phone toward you and back twice, like a gentle nod. |

### Can I shake my phone to turn on the flashlight?

Use two short chops in the same direction for the shake-to-light shortcut. If Motion misses your double chop, open **Calibrate flashlight** and repeat your usual double chop three times.

### Do I flip or twist my phone to open the camera?

Twist your wrist twice, as if turning a doorknob. Flipping the phone face down is a separate shortcut for silencing calls and notifications.

## Set up gesture controls

1. Install the APK, open Motion and enable the shortcuts you want. Grant the permissions for those features.
2. Turn on **Listen for gestures**. Start at 50% sensitivity. Raise it if a gesture is hard to trigger, or lower it to reduce accidental activation.
3. For a closer match, calibrate the flashlight, camera or calculator by repeating its gesture three times.

### Can I use the flashlight with the screen off?

Enable **Screen-off listening** in Settings. Picking up your phone or taking it out of your pocket starts a short listening window. Double chop during that window. You can adjust its duration to balance battery use and response time. Wake-up behavior depends on your phone’s sensors.

## APK downloads and updates

Install over 1.3 or later to keep settings. Earlier test builds use separate signing keys. Android normally blocks downgrades. Uninstalling clears settings.

This repository hosts APKs, release notes and screenshots. Motion 1.11+ checks GitHub daily by default. Change this under Settings → Updates. Installation requires your approval.

### Previous and current versions

* [Motion 1.12.3](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.12.3/Motion.apk) — Interrupted calibration recovery, animated listening feedback and sensor restart fixes.
* [Motion 1.12.2](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.12.2/Motion.apk) — Angle-based calibration and independent double-rock confirmation.
* [Motion 1.12.1](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.12.1/Motion.apk) — Calculator gesture timing and calibration fixes.
* [Motion 1.12](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.12/Motion.apk) — Double-rock calculator, battery improvements, rounded controls and optional update reminders.
* [Motion 1.11](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.11/Motion.apk) — Automatic update checks, optional alerts, verified downloads and version history.
* [Motion 1.10](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.10/Motion.apk) — Adjustable listening window.
* [Motion 1.9](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.9/Motion.apk) — Pickup and pocket removal detection.
* [Motion 1.8](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.8/Motion.apk) — Three-round calibration and reduced battery use.
* [Motion 1.7](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.7/Motion.apk) — Individual gesture calibration.
* [Motion 1.6](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.6/Motion.apk) — Settings and hue controls.
* [Motion 1.5](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.5/Motion.apk) — Selectable launcher icons.
* [Motion 1.4](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.4/Motion.apk) — Native camera lens requests.
* [Motion 1.3](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.3/Motion.apk) — Permanent signing, calibration sensitivity adjustments and phone camera option.
* [Motion 1.2](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.2/Motion.apk) — First-run permission setup. Legacy test signature. Incompatible with in-place updates.
* [Motion 1.1](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.1/Motion.apk) — Motion Camera and lens switching. Legacy test signature. Incompatible with in-place updates.
* [Motion 1.0](https://github.com/CrackedJudgement/Motion-Releases/releases/download/v1.0/Motion.apk) — Original gesture controls. Legacy test signature. Incompatible with in-place updates.

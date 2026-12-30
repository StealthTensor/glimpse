# Glimpse

Face unlock for KDE on Linux, with a normal webcam: look at the laptop instead of typing your password for `sudo`, the lock screen, admin prompts and the apps you choose.

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.gif" width="760" alt="KDE's app menu is open and KCalc is clicked. A black notch drops from the top of the screen with a face symbol, turns into a circle while it checks, and the calculator opens."></a>
</p>
<p align="center"><sub>Opening a protected app on my laptop. <a href="assets/demo.mp4">The full recording</a> is a video.</sub></p>

## What it does

- **Lock screen and login:** on KDE's lock screen the notch comes down, checks your face and opens the session. The SDDM login screen can use your face too.
- **`sudo` and admin prompts:** a look instead of a password, also when Dolphin asks for admin rights.
- **Apps:** `glimpse protect kcalc` makes an app ask for your face before it opens. `glimpse run COMMAND` does the same for one command.
- **Folders:** right-click a folder in Dolphin to lock or unlock it.
- **Dark rooms:** if the picture is too dark, the screen lights up to help the camera.
- **Your password always works.** No match, no camera or no service means you get the usual password prompt. `su` always asks for the password.

Everything runs on the laptop. Nothing is sent anywhere.

## How it works

```mermaid
flowchart LR
  A[sudo, lock screen,<br/>login, admin prompt] --> B[small C module]
  B <--> C[Glimpse service]
  D[webcam] --> C
  C --> E[notch]
  B -->|no match| F[password prompt]
```

- **Asking:** Linux lets programs plug into its login checks (this is called PAM). [`pam_glimpse.c`](pam/pam_glimpse.c) is that plug. It has no AI in it, it only asks the service.
- **Finding the face:** [YuNet](src/glimpse/engine/detector.py), a small face finder, marks the eyes, nose and mouth. The face is then [turned upright](src/glimpse/engine/aligner.py) and cut out.
- **Comparing:** [ArcFace](src/glimpse/engine/embedder.py) turns the face into 512 numbers. These are compared with the ones saved when you enrolled. [Three pictures in a row](src/glimpse/daemon/session.py) must match.
- **Storing:** only the numbers are kept, in an [encrypted file](src/glimpse/storage/vault.py) that only you can read. Its key lies next to it.

On my laptop (HP Victus 15, Core i5-13500H) a check took about half a second. `glimpse verify` shows the time on yours.

## Run it

You need KDE Plasma 6 on Ubuntu or Kubuntu, Python 3.11 or newer, a webcam, `gcc` and the PAM headers (`libpam0g-dev`). The Python packages take about 750 MB.

The installer changes your login files. It keeps a backup of the ones it edits, but **keep a second terminal open as root** until you have seen `sudo` work.

```bash
git clone https://github.com/StealthTensor/glimpse && cd glimpse
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

# four files still contain the folder on my laptop, this puts yours in
sed -i "s#/home/[^ ]*/Glimpse/#$PWD/#" systemd/*.service autostart/glimpse-ui.desktop ui/qml/GlimpseLockNotch.qml

sudo ./install.sh
glimpse enroll        # six poses, 23 pictures
glimpse verify        # try it
```

`glimpse diag` opens a window with the camera picture and the live score. All commands are in `glimpse --help`.

The limits per service are in [`config/policy.yaml`](config/policy.yaml). After a change, run `sudo systemctl restart glimpsed`.

To remove it, run `sudo ./uninstall.sh`. It puts the backups back, and deletes `/etc/pam.d/kde` and `/etc/pam.d/kscreenlocker`.

## Limits

- **It is for comfort, not for more safety.** A normal webcam sees colour but no depth, so this is weaker than Windows Hello or a good password.
- Locked apps and folders keep casual hands off. They are not encrypted.
- Nobody but me has looked at its security.
- I have used it on one laptop with Kubuntu 25.10 and Plasma 6.4, with one face. The installer expects Ubuntu's login files, so it does not fit Arch or Fedora.
- If the notch does not show up, check the `DISPLAY` line in `systemd/glimpse-ui.service`. It is set for my screen.

## Credits and licence

The face model comes from [InsightFace](https://github.com/deepinsight/insightface), which allows its models for non-commercial research only. YuNet comes from the [OpenCV Zoo](https://github.com/opencv/opencv_zoo). My code is under [GPL-3.0](LICENSE).

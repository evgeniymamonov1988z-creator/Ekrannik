# Ekrannik (Экранник)

An independent MIT-licensed Windows screen recorder by Evgeniy Mamonov.
Record your screen with microphone audio, pause and resume, then save a video.

This repository contains the MIT-licensed source edition. The default application
uses a three-day demo and the original activation mechanism. MIT grants permission
to modify and redistribute the source; the demo is not a restriction on MIT rights.
Launch telemetry and analytics browser pages remain disabled.
It is separate from `Zapis-ekrana` and is not deployed to the commercial website.

## Requirements and source run

Windows 10 or later; Python 3.11; FFmpeg; PyAudioWPatch.
Install Python dependencies with `python -m pip install -r requirements.txt`,
then run `pythonw screen_recorder.pyw` (or `start.cmd`).
Install FFmpeg in PATH, or allow the application's explicit download prompt.

## Download and build

Download previews from [Releases](https://github.com/evgeniymamonov1988z-creator/Ekrannik/releases).
Use the **Open Source Windows build** workflow in GitHub Actions.
Builds are unsigned unless a release explicitly states otherwise. Do not treat
an unsigned preview as a SignPath-approved release.

## Code signing policy

See [Code signing policy](CODE_SIGNING.md). We are preparing an application to
SignPath Foundation. No approval, certificate or SignPath signature is claimed.

## Privacy and dependencies

See [Privacy policy](PRIVACY.md) and [Third-party notices](THIRD_PARTY_NOTICES.md).
Recordings remain on the user's computer; choose the recording destination in the app.

## Uninstall

For the portable preview: close the application and delete its executable and
extracted folder. Delete `%APPDATA%\MAMONOV` only if no other MAMONOV application
uses it. FFmpeg downloaded by this edition is stored under the user's
`Mamonov/Mamonov video/bin` recording directory; remove only the unwanted
FFmpeg files, not recordings. Source installation can create shortcuts and a
program folder; remove these manually if you used `install.py`.

## License and maintainer

[MIT License](LICENSE). Copyright © 2026 Evgeniy Mamonov
(Мамонов Евгений Геннадьевич). Third-party software retains its own licenses.
Maintainer: [evgeniymamonov1988z-creator](https://github.com/evgeniymamonov1988z-creator).
Contact: info@evgeniymamonov.com.

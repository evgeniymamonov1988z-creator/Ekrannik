# Privacy policy — Ekrannik MIT edition

This policy applies only to this repository's open-source edition, not the
commercial site or other MAMONOV programs.

Screen and microphone recordings are processed locally and saved on the user's
computer. The application does not upload recordings and does not send launch
telemetry or open analytics pages. The application uses the original three-day demo and local activation checks.
These checks do not send launch telemetry. A user may explicitly open the purchase
link in their browser; the commercial website then applies its own privacy policy.

If FFmpeg is absent, the application asks permission before downloading it from
GitHub's BtbN/FFmpeg-Builds project. GitHub and its delivery providers receive the
normal connection information, including IP address and request metadata.
Declining is supported; install FFmpeg yourself to use recording.
GitHub privacy policy: https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

The optional source installer `install.py` contacts package/download providers
when explicitly run by the user (pip packages and FFmpeg). The Git-based updater
is an optional source tool and contacts the configured repository when invoked.
It is not included in the portable OSS build. Use the main application or portable
preview if you do not want these installation/update operations.

Local application settings/logs may be stored in the program's folders and
%APPDATA%/MAMONOV. Remove only files you no longer need; this directory can be
shared with other MAMONOV programs. Nothing in this policy asserts the privacy
behavior of unrelated programs.

Maintainer/contact: Evgeniy Mamonov, info@evgeniymamonov.com.

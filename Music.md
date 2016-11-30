## Client setup
 * Setup a Pi as outlined in [RPi setup](RPi-setup)
 * Install snapclient from https://github.com/badaix/snapcast/releases/latest
 * Add `Restart=always` under `[Service]` in `/etc/systemd/system/multi-user.target.wants/snapclient.service`
 * Set 0dB gain (not max.) in `alsamixer`
 * Store with `sudo alsactl store`
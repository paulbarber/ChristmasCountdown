# ChristmasCountdown

A Python 3 program and scripts to show days, hours, mins and seconds until Christmas Day,
with falling snow. After Christmas it counts down to New Year, then on to the next Christmas.

Intended for use on a Raspberry Pi without the desktop running. Runs full screen for use with a projector.

## Setup

**See [SETUP.md](SETUP.md)** for step-by-step instructions to build a Raspberry Pi Zero 2 W
box that starts the countdown automatically at power-on.

In short, on Raspberry Pi OS Lite:

    sudo apt install python3-tk xserver-xorg xinit x11-xserver-utils

## Use

### From the command line (over SSH)

Log in from another computer with `ssh yourname@countdown.local` (the username and
hostname set in Raspberry Pi Imager), then:

| To… | Run |
|---|---|
| Restart the countdown (e.g. after changing settings) | `pkill -f ChristmasCountdown.py` |
| Update to the latest version and restart | `cd ~/ChristmasCountdown && git pull && pkill -f ChristmasCountdown.py` |
| Restart the whole Pi | `sudo reboot` |
| Shut down safely | `sudo poweroff` (wait for the green light to stop, then unplug) |

With auto-start set up as in [SETUP.md](SETUP.md), the countdown starts again by itself a few
seconds after `pkill` stops it, so `pkill` acts as a restart. To stop it for good, turn
auto-start off with `sudo raspi-config nonint do_boot_behaviour B1 && sudo reboot`
(and `B2` instead of `B1` to turn it back on).

### By hand on the Pi's own screen

Without auto-start, from the Pi's own console (not inside a desktop session or over SSH):

    ./RUN_ChristmasCountdown.sh     # start
    ./STOP_ChristmasCountdown.sh    # stop

Escape or Ctrl-C in the window also quits. The scripts find each other relative to their
own folder, so the repo can live anywhere.

### Fitting the text to your window

If the projected picture is wider than your window, keep the text inside the part the
window shows with a `local_config.json` file next to `ChristmasCountdown.py`. It isn't in
git, so `git pull` never overwrites it and each Pi can have its own settings.

| Setting | Meaning | Default |
|---|---|---|
| `text_width` | Fraction of the picture's width the text must fit inside, e.g. `0.7` if the window shows the middle 70% | `0.94` |
| `text_scale` | Text size: `1.0` is the normal size, `1.2` is 20% bigger | `1.0` |
| `text_shift` | Moves the text sideways, as a fraction of the width (`-0.1` = left, `0.1` = right) | `0.0` |

Any line that would be wider than `text_width` is shrunk to fit, so `text_scale` can be set
generously. The snow still fills the whole picture. For example:

    echo '{"text_width": 0.7, "text_scale": 1.2}' > ~/ChristmasCountdown/local_config.json
    pkill -f ChristmasCountdown.py

Adjust and repeat until it looks right. Delete the file to go back to the defaults.

## Browser version

`index.html` is a self-contained version that runs in any browser (no install, no Pi).
Hosted with GitHub Pages at https://paulbarber.github.io/ChristmasCountdown/ -
click or tap for full screen. It uses the device's own clock.

On a phone, use "Add to Home Screen" (Safari share menu, or the Chrome menu) to get a
Christmas tree icon that opens the countdown full screen.

Buttons along the bottom: **Flurry** (a burst of snow), **Fireworks** (5 seconds of fireworks)
and **Donate** (opens the Christmas Countdown JustGiving page in a new tab).

## Remote buttons (phones control the projector)

When someone presses **Flurry** or **Fireworks** on the web page, the same effect plays on
every projector linked to this repo, as well as on their own screen. Presses travel through
the free public [HiveMQ MQTT broker](https://www.hivemq.com/mqtt/free-mqtt-broker/), which
needs no account: the web page connects over a secure WebSocket and the Pi over MQTT with
TLS, both with small built-in clients (no libraries). Each press sends only the button name
and random ids.

(Until December 2026 this used ntfy.sh, but ntfy.sh now refuses messages sent from web pages
on other sites. A self-hosted ntfy server still works: see `relay` below.)

Projectors that listen:

- **Raspberry Pi** (`ChristmasCountdown.py`): listens automatically. Nothing extra to install.
  Press `f` or `s` on a keyboard attached to the Pi to test fireworks or snow locally.
- **A browser used as a projector**: open the page with `?projector` on the end, e.g.
  `https://paulbarber.github.io/ChristmasCountdown/?projector`. This hides the buttons and listens.

### config.json

| Setting | Meaning |
|---|---|
| `remote_buttons` | `true` to link the web page and projectors, `false` to turn it off |
| `relay` | The message relay. A `wss://` address is an MQTT broker's WebSocket, used by the web page (default `wss://broker.hivemq.com:8884/mqtt`). An `https://` address is an ntfy server you host yourself |
| `relay_pi` | The same MQTT broker as the Pi connects to it, default `mqtts://broker.hivemq.com:8883`. Not used with ntfy. Another public broker works too, e.g. `wss://broker.emqx.io:8084/mqtt` with `mqtts://broker.emqx.io:8883` |
| `channel` | Any random text. Change it to start a fresh, separate channel |
| `repo` | Leave empty unless hosting somewhere other than GitHub Pages (see below) |

### Who is linked to whom

The channel used is worked out from `channel` **plus the GitHub owner/repo** that each copy
comes from: the web page from its GitHub Pages address, and each Pi from the repo it was
`git clone`d from. So:

- The website and **every Pi cloned from the same repo** share a channel. Add as many
  projectors as you like; they all respond.
- **A fork is automatically separate**, even though it copies `config.json`, because its
  owner name is different.
- To **start a fresh channel** (e.g. if someone finds a way to spam it), change `channel`,
  commit, then run `git pull` and reboot on each Pi.
- **Hosting somewhere else** (your own domain, or a Pi set up from a zip rather than
  `git clone`): set `repo` to the same value, e.g. `"paulbarber/christmascountdown"`, in the
  config used by the site and by every Pi. A fork that keeps a `repo` setting would share
  your channel, so forks should clear it or change `channel`.

### Press counts

A browser projector (`?projector`) shows a small line at the bottom, e.g.
`❄ 142 flurries · ✨ 87 firework shows · 31 today`. Each projector keeps its own count in
its browser's storage, so it survives reloads and restarts. It counts the presses it
receives while it is running; an MQTT broker keeps no history, so presses made while that
projector was off aren't counted (a self-hosted ntfy relay can catch those up). Daily totals
are kept too.

To start the counts again from zero, open the projector page once with `&reset` on the end,
e.g. `.../ChristmasCountdown/?projector&reset`.

Anyone who can press the public buttons can already make it snow, so the channel isn't a
secret. Projectors ignore anything except Flurry and Fireworks, act on each at most once
every 0.7 s, and the web buttons have a short cooldown.

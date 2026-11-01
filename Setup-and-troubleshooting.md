# Setup and troubleshooting

This is the first-run guide for the common setup problems found while running
Immich Relay on Linux and Android.

## Install or upgrade

```bash
curl -fsSL https://raw.githubusercontent.com/ifeelsam/immich-relay/main/scripts/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
immich-relay version
```

The installer writes to `~/.local/bin`. To install a specific release, that
version must exist on the [Releases](https://github.com/ifeelsam/immich-relay/releases)
page with Linux archives and `checksums.txt`:

```bash
curl -fsSL https://raw.githubusercontent.com/ifeelsam/immich-relay/main/scripts/install.sh | sh -s -- 0.1.4
```

If curl returns HTTP 404, check the repository is
`ifeelsam/immich-relay` and that the requested release has actually been
published. Do not use the old `immich-relay/immich-relay` raw-GitHub URL.

## Immich server URL

Relay accepts public, LAN, and local server addresses, for example:

```text
http://localhost:2283
http://192.168.1.50:2283
https://photos.example.com
```

`localhost` is the machine running Relay. Use a LAN or container-reachable
address if Immich is running elsewhere.

## Android destination

Both of these are supported aliases for Android shared internal storage:

```text
/sdcard/DCIM/ImmichRelay
/storage/emulated/0/DCIM/ImmichRelay
```

They are not removable SD-card paths. Relay intentionally rejects unsafe paths
outside shared storage and path traversal.

## USB ADB

Enable **Developer options → USB debugging**, connect a data-capable cable,
unlock the phone, and accept the RSA authorization prompt. Success looks like:

```text
$ adb devices -l
<serial>  device  ...
```

### `no permissions; see ...`

Example:

```text
a1862ff873f6  no permissions; see [http://developer.android.com/tools/device.html]
```

This is Linux USB/udev access, not an Android authorization failure. On Arch:

```bash
sudo pacman -S android-udev
getent group adbusers >/dev/null && sudo usermod -aG adbusers "$USER"
```

Log out and back in if the group was added; then unplug/reconnect the phone:

```bash
adb kill-server
adb devices -l
```

If it remains `no permissions`, use `lsusb` to identify the phone's vendor and
product IDs. They may need a custom rule; see the [ArchWiki ADB guide](https://wiki.archlinux.org/title/Android_Debug_Bridge).
Do not run Relay with `sudo`: that uses a separate root ADB key and makes the
user service unreliable.

### `unauthorized`

Unlock the phone and accept the USB debugging fingerprint. If it never appears,
revoke USB debugging authorizations in Developer options, reconnect, and accept
the new prompt.

## Wireless debugging (Android 11+)

Wireless debugging is ADB over Wi-Fi and bypasses USB udev permissions. The
phone and computer must be on the same Wi-Fi network.

1. Enable **Developer options → Wireless debugging** on the phone.
2. Select **Pair device with pairing code**. It displays an IP address, a
   pairing port, and a code.
3. Pair using the pairing port:

   ```bash
   adb pair <phone-ip>:<pairing-port>
   ```

4. The Wireless debugging page has a separate debug/connection port. Use it:

   ```bash
   immich-relay device connect <phone-ip>:<debug-port>
   adb devices -l
   ```

5. The list must show `<phone-ip>:<debug-port>  device`; then run:

   ```bash
   immich-relay setup
   ```

With `android.device_serial: auto`, Relay selects the one authorized ADB device
and ignores USB entries that say `no permissions`, `unauthorized`, or `offline`.
If multiple authorized phones are connected, enter the intended
`<phone-ip>:<debug-port>` at the setup serial prompt.

The debug port can change after network changes, toggling Wireless debugging,
or locking the phone. Re-run `immich-relay device connect` with the current
port, and pair again if Android requires it.

## Before moving real files

```bash
immich-relay doctor
immich-relay sync --once --dry-run
```

Enable Google Photos backup for the `ImmichRelay` device folder. Relay can
verify delivery to Android but cannot prove that Google Photos uploaded an
individual file; only confirm a batch after checking Google Photos.

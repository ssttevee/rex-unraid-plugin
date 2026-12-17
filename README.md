# Rex

Native Unraid plugin for [Rex Server](https://www.superlogical.com/rex/docs) -
a terminal and workspace server. Installs the rex binary directly on Unraid
(no Docker) and runs it as a service **before the array starts**.

## Install

Once listed in **Community Applications**, install *Rex* from the Apps page.

Directly, from the Unraid **Plugins** page -> *Install a plugin*, paste:

    https://raw.githubusercontent.com/ssttevee/rex-unraid-plugin/main/rex.plg

or over SSH as root:

    plugin install https://raw.githubusercontent.com/ssttevee/rex-unraid-plugin/main/rex.plg

The plugin downloads the latest stable rex build (SHA256-verified), installs
it, and adds a **Rex** page under the Utilities menu. It starts the server
before the array on every boot.

## Version manager

- On every boot (and every plugin install) the plugin queries the rex release
  API (`https://blob.superlogical.com/api/releases/rex/stable`) and installs
  the latest **stable** build, SHA256-verified.
- Turn **automatic updates** off on the Rex page to keep the installed
  version; use **Check for updates** / **Update now** to update manually.
- Downloads are cached at `/boot/config/plugins/rex/` (one tarball per
  installed version), so later boots work offline. Air-gapped first install:
  pre-place `rex-linux-<arch>-<version>.tar.gz` in that directory.

## The service

- Runs as root; the socket is `/run/user/0/rex/server.sock` (linger is
  enabled for root so the directory survives logouts).
- Started from the plugin install script, which Unraid runs in
  `/etc/rc.d/rc.local` - **before** the `go` script starts emhttpd and the
  array.
- Every server option is configurable on the **Rex** page (Utilities menu):
  listeners, Tailscale integration, limits, logging, and advanced options.
  Settings persist in `/boot/config/plugins/rex/rex.conf`.

## Tailscale

Two independent ways to expose the server on a tailnet:

1. **Host Tailscale (recommended)** - toggle **Tailnet (host tailscaled)** on
   the Rex page (port 7297 by default, editable). Rex then serves on this
   machine's own Tailscale address through the host's `tailscaled` - no
   separate rex device, no extra sign-in. Because the host's Tailscale usually
   comes up with the array, a tailnet listener that is not ready yet is
   retried in the background for up to 30 minutes instead of blocking the
   server.
2. **Embedded tsnet** - the *Embedded Tailscale* section runs rex's own
   tailnet node (a separate device named e.g. `rex`), with optional
   Headscale control URL, auth key, and ACL tags.

By default only the tailnet node's owner is admitted; the page's allow
options widen that per the Tailscale ACLs.

## Connect to it

Rex is reached over SSH (the recommended method). From another machine that
has rex installed:

    rex hosts add unraid ssh://root@<unraid-ip>
    rex -S unraid ls

Or in **Rex for Mac**: *Add Remote Host...* and enter `ssh://root@<unraid-ip>`.

This requires SSH access to Unraid as root. A connection to the server can
run anything the server (root) can, so control access carefully.

## Manage it

- **Web UI:** the **Rex** page (Utilities menu) - status, Start/Stop/Restart,
  version manager, and all settings.
- **Command line** (over SSH as root), via the plugin helper:

      /usr/local/emhttp/plugins/rex/rexctl.sh status
      /usr/local/emhttp/plugins/rex/rexctl.sh restart
      /usr/local/emhttp/plugins/rex/rexctl.sh update check

  or rex itself: `rex server status|start|stop|logs`, `rex ls`.

## Notes

- Session state is kept in memory and does not survive a reboot.
- Options only apply when the server (re)starts; *Save & Apply* restarts it
  for you when it is running.

## Uninstall

Remove the plugin from the Unraid Plugins page. This stops the server and
removes the binary, the web page, the helper script, and everything under
`/boot/config/plugins/rex/` (settings, cache, log).
# DelugeVPN PIA workaround

Mediabox builds this image locally through Docker Compose. The patched scripts
come from [Binhex's arch-int-vpn](https://github.com/binhex/arch-int-vpn) and are
licensed under GPL-3.0. The build pins the Binhex base used to test the fix.
The local image is excluded from Watchtower because Compose builds it from source.

The patch keeps PIA website addresses out of the OpenVPN server list, accepts old
`.privacy.network` names during port-forward validation, and sets a 10-second
server polling timeout. The existing VPN firewall and strict port forwarding
remain in effect. VPN switching still uses the selected OpenVPN profile.

Binhex announced that the archived VPN images will be removed from its registry
on March 1, 2027. Fresh builds need the pinned base or a locally preserved copy.
The Dockerfile accepts `DELUGEVPN_BASE` as a build argument for a local copy of
the same base. Plan a migration to a maintained image before relying on this for
new installs.

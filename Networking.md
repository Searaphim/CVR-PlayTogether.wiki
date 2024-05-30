Port Forwarding
==============
The following ports need to be open. (Ensure they are open on the router/modem and firewall)

**This is only required if UPNP doesn't work and you are not using a VLAN solution** such as ZeroTier. Some ISPs will block these ports regardless, if contacting them to open them up isn't an option or you don't have router access then a VLAN/VPN (ZeroTier, Tailscale, Wireguard, etc.) solution is worth trying. You can also try Steam Remote Play Together or Parsec.

`TCP | 47984 |`

`TCP | 47989 |`

`TCP | 48010 |`

`UDP | 47998 - 48000`

Firewall
============
Just make sure it's not blocking anything. If things don't work it's worth investigating there.
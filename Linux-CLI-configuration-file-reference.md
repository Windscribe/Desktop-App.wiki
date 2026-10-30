This page describes the configuration file for the Linux CLI-only build (version 2.25).  The configuration file is located at `~/.config/Windscribe/windscribe_cli.conf`.  Changes take effect as soon as the file is saved.

Please note that values are case-sensitive and must match exactly (protocol names in ManualConnectionProtocol are the only exception).  A value that is not recognized is not kept: the setting falls back to a fixed value, which is usually its default.  Where the fallback differs from the default, the Comments column says so.

## General

This section contains settings relating to the general operation of the client.  These keys go in the `[General]` section.

Name | Default | Allowed values | Description | Comments
--- | --- | --- | --- | ---
Language | (system language) | ar, be, cs, de, el, en, es, fa, fr, hi, id, it, ja, ko, pl, pt, ru, sk, tr, uk, vi, zh-CN, zh-TW | Displayed language for CLI (does not affect 'help') |
LaunchOnStartup | true | true, false | If true, the Windscribe user service (`systemctl --user`) is started when the current user logs in. | If you want to make Windscribe launch at boot instead, you should enable linger on your user with `loginctl enable-linger <username>`
UpdateChannel | Release | Release, Beta, Guinea Pig | Choose whether to receive stable, beta, or experimental builds. |

## Advanced

This section contains advanced settings.  You should not be touching these unless instructed by our support team.

Name | Default | Allowed values | Description | Comments
--- | --- | --- | --- | ---
DNSManager | Auto | Auto, resolvconf, systemd-resolved, NetworkManager | Sets the underlying DNS manager on your system. |
DNSPolicy | Cloudflare | OS Default, OpenDNS, Cloudflare, Google, Control D | Sets the DNS server the app uses for its own lookups (for example, to reach the Windscribe API). | An unrecognized value falls back to OS Default, not Cloudflare.

## Connection

This section contains connection settings.

Name | Default | Allowed values | Description | Comments
--- | --- | --- | --- | ---
AllowLANTraffic | false | true, false | If `true`, allows traffic to RFC 1918 networks and link-local addresses while connected to VPN. |
AmneziawgPreset | (empty) | Name of an AmneziaWG preset, exactly as listed by `windscribe-cli amneziawg` (the full name, e.g. `E - Baseline No Junk`) | The AmneziaWG preset to use when ProtocolTweaksMethod=1. | Ignored unless ProtocolTweaksMethod=1.  If empty, or the name is not in the list, the first preset is used (or a built-in one if the list has never been fetched).  CircumventCensorship does not affect this.
Autoconnect | false | true, false | If `true`, connects automatically when on a Secured network. |
AutosecureNetworks | true | true, false | If `true`, when joining a new network, it is marked Secured by default. |
CircumventCensorship | false | true, false | If `true`, pads the app's own requests to the Windscribe API so they are harder to block, and uses anti-censorship options for the emergency connection. | This does not change the VPN connection itself.  To obfuscate the VPN connection, use ProtocolTweaksMethod and AmneziawgPreset.
ConnectedDNSMode | Auto | Auto, Custom, Local DNS | If `Auto`, use R.O.B.E.R.T. for DNS after connecting VPN.  If `Custom`, use the servers configured below.  If `Local DNS`, use a DNS server running on this computer (127.0.0.1). |
ConnectedDNSUpstream1 | | IP address or URL | If ConnectedDNSMode is Custom, this DNS server is used when connected to VPN. | You must set ConnectedDNSMode=Custom for this to take effect.  An invalid value is cleared and ConnectedDNSMode goes back to Auto.
ConnectedDNSUpstream2 | | IP address or URL | This DNS server is used for SplitDNS.  See SplitDNS. | You must set ConnectedDNSMode=Custom and SplitDNS=true for this to take effect. |
ConnectionMode | Auto | Auto, Manual | If `Manual`, specify which protocol/port to use with ManualConnectionProtocol and ManualConnectionPort. |
CustomSniDomain | (empty) | A hostname | Sends this hostname as the TLS SNI instead of the real one.  Empty means the real one. |
DecoyTrafficEnabled | false | true, false | If `true`, sends background traffic so the volume of your real traffic is harder to observe. | This uses real bandwidth.
DecoyTrafficVolume | Low | Low, Medium, High | How much decoy traffic to send. | You must set DecoyTrafficEnabled=true for this to take effect.
FirewallMode | Auto | Auto, Manual, Always On, Always On+ | If `Auto`, enabled when specified by FirewallWhen.  If `Manual`, you must turn it on and off yourself.  If `Always On`, the firewall stays on even when disconnected.  `Always On+` also stays on when disconnected, but only allows the VPN server address: the app cannot reach the Windscribe API (to log in, or to update the server list) until the VPN connects. | LAN traffic is still governed by AllowLANTraffic.
FirewallWhen | Before Connection | Before Connection, After Connection | Specifies when to turn the firewall on. | You must set FirewallMode=Auto for this to take effect.
IpStackEgress | Auto | Auto, IPv4 Only | Specifies IP stack behaviour.  Auto allows IPv4/IPv6 egress as appropriate.  IPv4 Only restricts to IPv4 only. |
MACAddressSpoofingAddress | | aabbccddeeff or AA:BB:CC:DD:EE:FF | The MAC address to spoof to.  You must set MACAddressSpoofingEnabled=true and MACAddressSpoofingInterface to the desired interface. | You must set MACAddressSpoofingEnabled for this to take effect.  This will be overridden if MACAddressSpoofingAutoRotate is true. |
MACAddressSpoofingAutoRotate | false | true, false | If `true`, changes the MAC address every time you connect to a network. | You must set MACAddressSpoofingEnabled for this to take effect. |
MACAddressSpoofingEnabled | false | true, false | If `true`, spoofs the MAC address specified on MACAddressSpoofingInterface | If MACAddressSpoofingInterface does not name an existing interface, spoofing is turned off.
MACAddressSpoofingInterface | (empty) | <interface name> | The network interface name on which to spoof. | You must set MACAddressSpoofingEnabled for this to take effect. |
ManualConnectionPort | 443 | UDP: 443, 80, 53, 123, 1194, 54783; TCP: 443, 587, 21, 22, 80, 123, 3306, 8080, 54783, 1194; Stealth: 443, 587, 21, 22, 80, 123, 3306, 8080, 54783, 8443; WStunnel: 443; WireGuard: 443, 80, 53, 123, 1194, 65142 | The port to connect to. | Note that these are typical allowed ports, but may vary. We recommend you stick with 443.  You must set ConnectionMode=Manual for this to take effect. |
ManualConnectionProtocol | WireGuard | WireGuard, UDP, TCP, Stealth, WStunnel | The protocol to connect with.  UDP and TCP are OpenVPN. | You must set ConnectionMode=Manual for this to take effect.  Not case-sensitive. |
PacketSizeMTU | -1 | -1, or 68 - 65535 | Sets a custom MTU.  -1 means not set.  Only affects UDP protocols. | You must set PacketSizeMode=Manual for this to take effect. |
PacketSizeMode | Auto | Auto, Manual | Set this to Manual to make PacketSizeMTU take effect. |
ProtocolTweaksMethod | 0 | 0, 1, 2 | Obfuscates the VPN connection with an AmneziaWG preset so it is harder to detect and block.  `0` (Auto): use a preset only when Windscribe suggests one.  `1` (Enabled): always use AmneziawgPreset.  `2` (Disabled): never. | Use the number, not the name.  To pick a preset, see AmneziawgPreset.
ProxyAddress | | 0.0.0.0 - 255.255.255.255 | If you have a LAN proxy, set it here. | You must set ProxyMode=HTTP for this to take effect. |
ProxyMode | None | None, HTTP | If set to `HTTP`, enables LAN proxy functionality. |
ProxyPassword | | | Your proxy password, if any |
ProxyPort | 0 | 0 - 65535 | Your LAN proxy port. |
ProxyUsername | | | Your LAN proxy username, if any. |
ServerRoutingMethod | 0 | 0, 1, 2 | How to reach the Windscribe servers.  `0` (Auto), `1` (Regular), `2` (Alternate). | Use the number, not the name.
ShareProxyGatewayEnabled | false | true, false | If `true`, enables a proxy server to share your connection. |
ShareProxyGatewayMode | HTTP | HTTP, SOCKS | Sets the mode for the proxy. | You must set ShareProxyGatewayEnabled=true for this to take effect. |
ShareProxyGatewayPassword | (empty) | | Password clients must use to connect to the proxy. | You must set ShareProxyGatewayRequireAuth=true for this to take effect.
ShareProxyGatewayPort | 0 | 0 - 65535 | Port for the proxy to start on. | A value of 0 means 'let Windscribe choose'.  You must set ShareProxyGatewayEnabled=true for this to take effect. |
ShareProxyGatewayRequireAuth | true | true, false | If `true`, clients must log in to the proxy with ShareProxyGatewayUsername and ShareProxyGatewayPassword. | If this key is missing from a file that already has ShareProxyGatewayEnabled=true (written by an older version), it is treated as `false` so an existing setup keeps working.
ShareProxyGatewayUsername | (empty) | | Username clients must use to connect to the proxy. | You must set ShareProxyGatewayRequireAuth=true for this to take effect.
ShareProxyGatewayWhileConnected | false | true, false | If `true`, the proxy is only enabled when VPN is connected, to ensure that all proxied traffic goes out via VPN. | You must set ShareProxyGatewayEnabled=true for this to take effect. |
SplitDNS | false | true, false | If true, allows you to use a different DNS server for some domains. Specify the domains in SplitDNSHostnames. |
SplitDNSHostnames | | (comma-separated list of domains) | See above. | You must set ConnectedDNSMode=Custom and SplitDNS=true for this to take effect. |
SplitTunnelingApps | | (comma-separated list of executable paths or Flatpak app IDs) | Apps to split-tunnel. | You must have SplitTunnelingEnabled=true for this to take effect.  Paths that do not exist are skipped. |
SplitTunnelingEnabled | false | true, false | Enables split-tunneling.  Specify apps or IPs/domains with SplitTunnelingApps and SplitTunnelingRoutes |
SplitTunnelingMode | Exclude | Exclude, Include | If `Exclude`, everything will be in the tunnel except apps/routes you specify.  If `Include`, everything will be outside the tunnel except apps/routes you specify. |
SplitTunnelingRoutes | | (comma-separated list of IPs or hostnames) | Specify IPs and/or hostnames to split tunnel.  IPs may be in CIDR format. | You must set SplitTunnelingEnabled=true for this to take effect. |

## Networks

This section contains network-specific settings.  Write each key as `<networkname>\<key>`, where `<networkname>` is the network name or Wi-Fi SSID, for example `MyHomeWifi\NetworkTrustType=Secured`.  If the network name contains `\`, `/`, `=` or `%`, write that character as `%5C`, `%2F`, `%3D` or `%25`; for example, the network `Home/Office` is written `Home%2FOffice\NetworkTrustType=Secured`.

A network that is not listed, or is listed without the protocol settings below, uses the global ConnectionMode, ManualConnectionProtocol and ManualConnectionPort.  A network that is not listed, or is listed without NetworkTrustType, gets the trust type set by AutosecureNetworks.

Name | Default | Allowed values | Description | Comments
--- | --- | --- | --- | ---
<networkname>\NetworkTrustType | Depends on `AutosecureNetworks` | Secured, Unsecured | Network-specific setting; Secured means Autoconnect will take effect on this network.  Unsecured means Windscribe will automatically disconnect when on this network. | Only applies to networks Windscribe has already seen.  Connect to the network once first.
<networkname>\ConnectionMode | Auto | Auto, Manual | If `Manual`, connections on this network use the protocol and port below instead of the global ones.  If `Auto`, the global connection settings apply. |
<networkname>\ManualConnectionProtocol | WireGuard | WireGuard, UDP, TCP, Stealth, WStunnel | The protocol to use on this network.  UDP and TCP are OpenVPN. | You must set `<networkname>\ConnectionMode=Manual` for this to take effect.  Not case-sensitive.
<networkname>\ManualConnectionPort | 443 | See ManualConnectionPort above | The port to use on this network. | You must set `<networkname>\ConnectionMode=Manual` for this to take effect.

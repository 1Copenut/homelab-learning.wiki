I always find myself needing the same few rules. I use pfSense (or will be) for building firewalls, so the format of these rules will be structured using pfSense's column flow. Rules match from top to bottom, so I'll assume these rules are added to the bottom of your own interface rules.

A word of note, for me and maybe for you. The **Source** represents traffic from a device, server, something on THIS interface. The **Destination** is where that traffic wants to go. Remember that and these rules will make a lot more sense.

Any firewall rules you need to allow traffic on this [interface](https://docs.netgate.com/pfsense/en/latest/interfaces/configure.html) should be added above these.

| Rule Type | Protocol | Source | Port | Destination | Port | Gateway | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Reject | IPv4v6* | * | * | [RCF 1918 alias](https://docs.netgate.com/pfsense/en/latest/firewall/aliases.html#network-aliases) | * | * | Deny access to any other RFC 1918 networks |
| Allow | IPv4 TCP | `YOUR_IP_RANGE_AND_CIDR` | * | * | 443 (HTTPS) | * | Allow access to the Internet |
| Reject | IPv4v6* | * | * | * | * | * | Explicit deny all |

## How to set your own DNS Servers

You can set the DNS server setting to a list of server that you would like to use. By default, only the first server in the list will be used, unless it fails or does not meet other configured requirements. Multiple entires are separated by a `,`.

DNS servers are configured using an URL scheme, the format is:

```plain
protocol://ip:port?parameter=value&parameter=value
```  

These are the possible values:

**Protocols**

  - `dot`: DNS-over-TLS (recommended)
  - `dns`: plain DNS
  - `tcp`: plain DNS over TCP

**IP**

DNS Server configurations **must** use the server IP address instead of it's hostname

**Port**

Make sure to always specify the server port!

**Parameters**

A DNS server configuration URL might have one or more the the following parameters configured.

- `name`: give your DNS server a name that is used for messages and logs
- `verify`: domain name to verify for "dot", required and only valid for "dot"
- `blockedif`: detect if the name server blocks a query, options:
  - `empty`: server replies with NXDomain status, but without any other record in any section
  - `refused`: server replies with Refused status
  - `zeroip`: server replies with an IP address, but it is zero (i.e. `0.0.0.0` for IPv4)

### Common Server Settings

Here are some common DNS Servers and their Portmaster configuration:

#### Quad9 (encrypted DNS)
```
dot://9.9.9.9:853?verify=dns.quad9.net&name=Quad9&blockedif=empty
dot://149.112.112.112:853?verify=dns.quad9.net&name=Quad9&blockedif=empty
```

#### Quad9 (plain DNS)
```
dns://9.9.9.9:53?name=Quad9&blockedif=empty
dns://149.112.112.112:53?name=Quad9&blockedif=empty
```

#### AdGuard (encrypted DNS, default flavor)
```
dot://176.103.130.130:853?verify=dns.adguard.com&name=AdGuard&blockedif=zeroip
dot://176.103.130.131:853?verify=dns.adguard.com&name=AdGuard&blockedif=zeroip
```

#### AdGuard (plain DNS, default flavor)
```
dns://176.103.130.130&name=AdGuard&blockedif=zeroip
dns://176.103.130.131&name=AdGuard&blockedif=zeroip
```

#### Foundation for Applied Privacy (encrypted DNS)
```
dot://94.130.106.88:853?verify=dot1.applied-privacy.net&name=AppliedPrivacy
dot://94.130.106.88:443?verify=dot1.applied-privacy.net&name=AppliedPrivacy
```

#### Cloudflare (encrypted DNS, with malware protection)
```
dot://1.1.1.2:853?verify=cloudflare-dns.com&name=Cloudflare&blockedif=zeroip
dot://1.0.0.2:853?verify=cloudflare-dns.com&name=Cloudflare&blockedif=zeroip
```

#### Cloudflare (plain DNS, with malware protection)
```
dns://1.1.1.2:53?name=Cloudflare&blockedif=zeroip
dns://1.0.0.2:53?name=Cloudflare&blockedif=zeroip
```

### Further Readings

- [How Safing Selects its Default DNS Providers](https://safing.io/blog/2020/07/07/how-safing-selects-its-default-dns-providers/)
- [We Are Updating Portmaster's Default DNS Servers](https://safing.io/blog/2020/07/07/we-are-updating-portmasters-default-dns-servers/)

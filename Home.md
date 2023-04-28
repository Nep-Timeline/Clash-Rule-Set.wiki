# Clash-Rule-Set
Rule Set for Clash Kernel.

## Features
*   **Ad Block**
*   **Auto Selection**
*   **No DNS Leak**

### Prerequisites
Clash Subscription conversion, Client with Clash(or Clash Meta) kernel

### Modify subscription link
1. Obtain the converted subscription link through subscription conversion
2. Modify the configuration in the converted subscription link to the configuration in the repository

Example:

Your subscription link is: https://sakion.top/proxy.yaml, Using ACL4SSR_Extend_Meta_Config.ini configuration

Before conversion: https://sakion.top/proxy.yaml

After conversion: https://sub.xeton.dev/sub?target=clash&new_name=true&url=https://sakion.top/proxy.yaml&insert=false&config=https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/config/ACL4SSR_Online.ini

Modified: https://sub.xeton.dev/sub?target=clash&new_name=true&url=https://sakion.top/proxy.yaml&insert=false&config=https://sakion.top/Clash-Rule-Set/ACL4SSR_Extend.ini

## FAQ
Q: How should I choose a configuration?

A: If you are using Clash kernel, we recommend using ACL4SSR_Extend_Config.ini. If your Clash is a Clash Meta kernel, we recommend that you use ACL4SSR_Extend_Meta_Config.ini.
If you do not want the configuration file to overwrite your settings, you can remove _Config identification.

Q: Why did I use the configuration but my DNS leaked?

A: If you use anti advertising applications such as AdGuard Home, you maybe exposed to DNS leak.
If your TUN mode configuration is incorrect, it can also lead to DNS leak! The most common is that the Clash adapter uses a DNS address hijacked by Clash, while your main adapter does not use it.
If you are using a transparent proxy, you may need to disable IPV6 in the controller or configuration file. Because IPV6 may also cause your DNS to leak! Using our TPROXY configuration will automatically shut down IPV6 for your safety reasons.
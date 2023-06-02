# Clash-Rule-Set
Rule Set for Clash Kernel.

## Features
*   **Ad Block**
*   **Auto Selection**
*   **No DNS Leak**
*   **Steam Supported**

### Prerequisites
Clash Subscription conversion, Client with Clash(or Clash Meta) kernel

### Modify subscription link
1. Obtain the converted subscription link through subscription conversion
2. Modify the configuration in the converted subscription link to the configuration in the repository

Example:

Your subscription link is: https://sakion.top/proxy.yaml, Using ACL4SSR_Extend.ini configuration

Before conversion: https://sakion.top/proxy.yaml

After conversion: https://sub.xeton.dev/sub?target=clash&url=https://sakion.top/proxy.yaml&config=https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/config/ACL4SSR_Online.ini

Modified: https://sub.xeton.dev/sub?target=clash&url=https://sakion.top/proxy.yaml&config=https://sakion.top/Clash-Rule-Set/ACL4SSR_Extend.ini

## FAQ
Q: How should I choose a configuration?

A: If you are using Clash kernel, we recommend using ACL4SSR_Extend_Config.ini. If your Clash is a Clash Meta kernel, we recommend that you use Meta_Config.ini.
If you do not want the configuration file to overwrite your settings, you can remove _Config identification.
Tip: RedirHost.ini is not recommended, and this configuration is only working in the Clash Meta kernel.

Q: Why is RedirHost not recommended?

A: Because compared to RedirHost, FakeIP is more secure. However, if you only want faster speed, then RedirHost's parsing speed will be faster than FakeIP. Of course, the specific speed depends on your operator and proxy server provider

Q: Why did I use the configuration but my DNS leaked?

A: If you use anti advertising applications such as AdGuard Home, you maybe exposed to DNS leak.
If your TUN mode configuration is incorrect, it can also lead to DNS leak! The most common is that the Clash adapter uses a DNS address hijacked by Clash, while your main adapter does not use it.

Reminder: Please use the IPv6 function of Box 4 Magisk with caution as it may cause DNS leak

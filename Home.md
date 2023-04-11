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

After conversion: https://api.dler.io/sub?target=clash&new_name=true&url=https://sakion.top/proxy.yaml&insert=false&config=https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/config/ACL4SSR_Online.ini&emoji=true&udp=true

Modified: https://api.dler.io/sub?target=clash&new_name=true&url=https://sakion.top/proxy.yaml&insert=false&config=https://sakion.top/Clash-Rule-Set/ACL4SSR_Extend_Meta_Config.ini&emoji=true&udp=true

## FAQ
Q: How should I choose a configuration?

A: If you are using Clash on your computer, we recommend using ACL4SSR_Extend_Config.ini. If your Clash is a Clash Meta kernel, we recommend that you use ACL4SSR_Extend_Meta_Config.ini. If you are using Clash on your mobile device, we recommend using ACL4SSR_Extend.ini. If your Clash is a Clash Meta kernel, we recommend that you use ACL4SSR_Extend_Meta.ini.
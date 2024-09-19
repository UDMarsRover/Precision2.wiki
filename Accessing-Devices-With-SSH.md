This article covers all things SSH. If you need to access the terminal of a Raspberry Pi or another device over a network, this information is for you. 

> [!WARNING]
> If you do not know what SSH is, or how it works, pleas [click here](https://www.cloudflare.com/learning/access-management/what-is-ssh/#:~:text=What%20is%20the%20Secure%20Shell,and%20encrypt%20connections%20between%20devices.) to learn more first.

## Table of Contents
- [Getting a Device's IP address](#Getting-a-Devices-IP-address)
---
## Getting a Device's IP Address
To access a device, you will need to know its ip address. To get this, it is important to know [your computer's IP](#Appendix-A-1) address first.


## 

## Appendix
### Appendix A-1
**Getting Your IP Address**


**Mac:**
- Using System Settings:
  - Open System Settings from the Apple menu.
  - Select Network.
  - Choose your network connection (e.g., Wi-Fi or Ethernet).
  - Click on Details to see your IP address.
- Using Terminal:
  - Open Terminal.
  - Type `ifconfig` and press Enter.
  - Look for the `inet` entry under your network interface (e.g., `en0` for Wi-Fi).

**Windows:**
- Using Command Prompt:
  - Press the Windows key and type cmd.
  - Open Command Prompt.
  - Type `ipconfig` and press Enter.
  - Look for the IPv4 Address under your network connection.
- Using Settings:
  - Open Settings.
  - Go to Network & Internet.
  - Select your network connection (e.g., Wi-Fi or Ethernet).
  - Your IP address will be listed under Properties.

**Ubuntu:**
- Using Terminal:
  - Open Terminal.
  - Type `ip addr show` and press Enter.
  - Look for the `inet` entry under your network interface (e.g., `eth0` for Ethernet or `wlan0` for Wi-Fi).
- Using GUI:
  - Click on the network icon in the top-right corner.
  - Select Connection Information.
  - Your IP address will be listed in the details.
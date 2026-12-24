# Awesome Connected Things Security [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

Security research and exploitation techniques for IoT, embedded, industrial, and automotive systems.

<p align="center">
  <a href="https://github.com/V33RU/awesome-connected-things-sec">
    <img src="/docs/images/banner.png" width="900"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/V33RU/awesome-connected-things-sec?style=flat-square&logo=github&label=Stars&color=gold"/>
  <img src="https://img.shields.io/github/forks/V33RU/awesome-connected-things-sec?style=flat-square&logo=git&label=Forks&color=blue"/>
  <img src="https://img.shields.io/github/last-commit/V33RU/awesome-connected-things-sec?style=flat-square&label=Updated&color=red"/>
  <img src="https://img.shields.io/badge/Resources-900%2B-blueviolet?style=flat-square"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&random=false&width=600&lines=Firmware+%E2%80%A2+Wireless+%E2%80%A2+Hardware+%E2%80%A2+Protocols;UART+%E2%86%92+JTAG+%E2%86%92+SWD+%E2%86%92+Firmware+%E2%86%92+Root;Hack+The+Planet%2C+One+Device+At+A+Time" alt="Typing SVG" />
</p>

<br/>

<p align="center">
  <a href="https://github.com/V33RU/awesome-connected-things-sec/blob/main/docs/ICS/Industrial-Control-Systems.md"><img src="https://img.shields.io/badge/🏭_ICS-SCADA_&_OT-ff6b6b?style=for-the-badge"/></a>&nbsp;
  <a href="https://github.com/V33RU/awesome-connected-things-sec/blob/main/docs/Automotive/automotive-security.md"><img src="https://img.shields.io/badge/🚗_AUTO-CAN_&_ECU-4ecdc4?style=for-the-badge"/></a>&nbsp;
  <a href="https://github.com/V33RU/awesome-connected-things-sec/blob/main/docs/Robotics/robotics-security.md"><img src="https://img.shields.io/badge/🤖_ROBOTICS-ROS_&_DDS-8b5cf6?style=for-the-badge"/></a>&nbsp;
  <a href="https://github.com/V33RU/awesome-connected-things-sec/blob/main/docs/awesome-collection.md"><img src="https://img.shields.io/badge/📚_AWESOME-COLLECTION-a855f7?style=for-the-badge"/></a>&nbsp;
  <a href="https://github.com/V33RU/awesome-connected-things-sec/blob/main/contributing.md"><img src="https://img.shields.io/badge/🤝_CONTRIBUTE-JOIN_US-f59e0b?style=for-the-badge"/></a>
</p>

<br/>

<p align="center">
  <a href="#hardware-attacks"><img src="https://img.shields.io/badge/⚡_Hardware-Hacking-dc2626?style=flat-square"/></a>&nbsp;
  <a href="#bluetooth--ble"><img src="https://img.shields.io/badge/📶_Bluetooth-BLE-2563eb?style=flat-square"/></a>&nbsp;
  <a href="#firmware-security"><img src="https://img.shields.io/badge/💾_Firmware-Analysis-16a34a?style=flat-square"/></a>&nbsp;
  <a href="#wireless-protocols"><img src="https://img.shields.io/badge/📡_Wireless-Protocols-9333ea?style=flat-square"/></a>&nbsp;
  <a href="#tools"><img src="https://img.shields.io/badge/🛠️_Tools-Arsenal-ea580c?style=flat-square"/></a>&nbsp;
  <a href="#labs-and-ctfs"><img src="https://img.shields.io/badge/🎮_Labs-CTFs-0891b2?style=flat-square"/></a>
</p>

<br/>

<p align="center">
  <a href="https://t.me/iotsrg"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>&nbsp;
  <a href="https://discord.gg/EH9dxT9"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"/></a>&nbsp;
  <a href="https://twitter.com/v33riot"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white"/></a>&nbsp;
  <a href="https://www.linkedin.com/in/veeraiot"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

---

## Contents

- [Hardware Attacks](#hardware-attacks)
  - [Fundamentals](#fundamentals)
  - [Interface Attacks](#interface-attacks)
  - [Memory Extraction](#memory-extraction)
  - [Side-Channel and Fault Injection](#side-channel-and-fault-injection)
  - [PCIe and DMA Attacks](#pcie-and-dma-attacks)
  - [Rowhammer Attacks](#rowhammer-attacks)
  - [CPU Microarchitectural Attacks](#cpu-microarchitectural-attacks)
  - [Vendor Chip Vulnerabilities](#vendor-chip-vulnerabilities)
- [Wireless Protocols](#wireless-protocols)
  - [RF Fundamentals](#rf-fundamentals)
  - [Bluetooth / BLE](#bluetooth--ble)
  - [Zigbee / Z-Wave](#zigbee--z-wave)
  - [LoRa / LoRaWAN](#lora--lorawan)
  - [Matter / Thread](#matter--thread)
  - [Cellular (GSM/LTE/5G)](#cellular-gsmlte5g)
  - [NFC/RFID](#nfcrfid)
  - [DECT (Digital Enhanced Cordless Telecommunications)](#dect-digital-enhanced-cordless-telecommunications)
  - [Wi-Fi](#wi-fi)
  - [USB](#usb)
  - [UWB (Ultra-Wideband)](#uwb-ultra-wideband)
  - [TETRA](#tetra)
- [Firmware Security](#firmware-security)
  - [Fundamentals](#fundamentals-1)
  - [Extraction](#extraction)
  - [Static Analysis Tools](#static-analysis-tools)
  - [Dynamic Analysis and Emulation](#dynamic-analysis-and-emulation)
  - [OTA Update Security](#ota-update-security)
  - [RTOS Security](#rtos-security)
  - [Reverse Engineering Tools](#reverse-engineering-tools)
  - [Online Assemblers](#online-assemblers)
  - [ARM Exploitation](#arm-exploitation)
  - [Binary Analysis](#binary-analysis)
  - [Secure Boot](#secure-boot)
  - [UEFI Security](#uefi-security)
  - [Symlink Attacks](#symlink-attacks)
  - [Router Firmware Analysis](#router-firmware-analysis)
  - [Router Exploitation](#router-exploitation)
  - [Secure Boot Bypasses](#secure-boot-bypasses)
- [Network and Web Protocols](#network-and-web-protocols)
  - [MQTT](#mqtt)
  - [CoAP](#coap)
  - [mTLS](#mtls)
  - [IoT Protocols Overview](#iot-protocols-overview)
  - [UPnP and Service Discovery](#upnp-and-service-discovery)
  - [Embedded TCP/IP Stack Vulnerabilities](#embedded-tcpip-stack-vulnerabilities)
  - [DNS and TLS](#dns-and-tls)
- [Cloud and Backend Security](#cloud-and-backend-security)
  - [AWS IoT Security](#aws-iot-security)
  - [Firebase / Cloud Misconfigurations](#firebase--cloud-misconfigurations)
- [Mobile Application Security](#mobile-application-security)
  - [Android](#android)
  - [iOS](#ios)
- [Industrial and Automotive](#industrial-and-automotive)
  - [ICS/SCADA](#icsscada)
  - [Automotive Security](#automotive-security)
  - [EV Chargers](#ev-chargers)
- [Critical Vulnerabilities and Zero-Days](#critical-vulnerabilities-and-zero-days)
  - [Medical Devices](#medical-devices)
  - [Vehicles](#vehicles)
  - [Mobile Zero-Click](#mobile-zero-click)
  - [Routers and Edge Devices](#routers-and-edge-devices)
  - [Cameras, NAS and Printers](#cameras-nas-and-printers)
  - [Energy, Drones and Robots](#energy-drones-and-robots)
- [Payment Systems](#payment-systems)
  - [ATM Hacking](#atm-hacking)
  - [Payment Village](#payment-village)
- [Tools](#tools)
  - [Hardware Tools](#hardware-tools)
  - [Software Tools](#software-tools)
  - [Fuzzing Tools](#fuzzing-tools)
  - [Pentesting Operating Systems](#pentesting-operating-systems)
  - [Search Engines](#search-engines)
- [Defensive Security](#defensive-security)
  - [Threat Modeling](#threat-modeling)
  - [Secure Development](#secure-development)
  - [Incident Response](#incident-response)
- [Learning Resources](#learning-resources)
  - [Training Platforms](#training-platforms)
  - [Cheatsheets](#cheatsheets)
  - [Vulnerability Guides](#vulnerability-guides)
  - [Pentesting Guides](#pentesting-guides)
  - [YouTube Channels](#youtube-channels)
  - [Books](#books)
  - [IoT Series](#iot-series)
- [Labs and CTFs](#labs-and-ctfs)
  - [Vulnerable Applications](#vulnerable-applications)
  - [CTF Competitions](#ctf-competitions)
  - [Continuous Learning Platforms](#continuous-learning-platforms)
  - [Lab Setup](#lab-setup)
- [Research and Community](#research-and-community)
  - [Technical Research](#technical-research)
  - [Blogs](#blogs)
  - [Community Platforms](#community-platforms)
  - [Villages](#villages)
  - [Researchers to Follow](#researchers-to-follow)
  - [Device-Specific Research](#device-specific-research)
  - [TrustZone and TEE Research](#trustzone-and-tee-research)
  - [Pwn2Own Research](#pwn2own-research)
- [MCP / AI Agent](#mcp--ai-agent)
  - [Bluetooth Reverse Engineering](#bluetooth-reverse-engineering)
  - [Network Traffic Auditing](#network-traffic-auditing)

## Hardware Attacks

### Fundamentals

- [IoT Hardware Guide](https://www.postscapes.com/internet-of-things-hardware/)
- [Intro to Hardware Hacking - Dumping Your First Firmware](https://web.archive.org/web/2021/https://blog.nvisium.com/intro-to-hardware-hacking-dumping-your-first-firmware)
- [An Introduction to Hardware Hacking](https://securityboulevard.com/2020/09/an-introduction-to-hardware-hacking/)
- [Hardware Toolkits for IoT Security Analysis](https://web.archive.org/web/2020/https://defcon-nn.ru/0x0B/Hardware%20toolkits%20for%20IoT%20security%20analysis.pdf)
- [Hardware Hacking for IoT Devices - Offensive IoT Exploitation](https://www.infosecinstitute.com/resources/hacking/hardware-hacking-iot-devices-offensive-iot-exploitation/)

### Interface Attacks

#### UART

- [Identifying UART Interface](https://www.mikroe.com/blog/uart-serial-communication)
- [Serial Terminal Basics](https://learn.sparkfun.com/tutorials/terminal-basics/all)
- [Reverse Engineering Serial Ports](https://www.devttys0.com/2012/11/reverse-engineering-serial-ports/)
- [Intro to Embedded RE: UART Discovery and Firmware Extraction via UBoot](https://voidstarsec.com/blog/uart-uboot-and-usb)
- [Using UART to Connect to a Chinese IP Cam](https://www.davidsopas.com/using-uart-to-connect-to-a-chinese-ip-cam/)
- [A Journey into IoT Hardware Hacking: UART](https://techblog.mediaservice.net/2019/03/a-journey-into-iot-hardware-hacking-uart/)
- [Accessing and Dumping Firmware Through UART](https://www.cyberark.com/resources/threat-research-blog/fantastic-rootkits-and-where-to-find-them-part-1)
- [UART Connections and Dynamic Analysis on Linksys e1000](https://www.youtube.com/watch?v=ix6rSV2Dj44)

#### JTAG

- [Hardware Hacking 101: Introduction to JTAG](https://www.riverloopsecurity.com/blog/2021/05/hw-101-jtag/)
- [How to Find the JTAG Interface](https://www.youtube.com/watch?v=_FSM_10JXsM)
- [Analyzing JTAG](https://nse.digital/pages/guides/hardware/jtag.html)
- [Bus Pirate JTAG Connections with OpenOCD](https://web.archive.org/web/2020/https://research.kudelskisecurity.com/2014/05/01/jtag-debugging-made-easy-with-bus-pirate-and-openocd/)
- [Extracting Firmware from External Memory via JTAG](https://www.youtube.com/watch?v=IadnBUJAvks)
- [The Hitchhacker's Guide to iPhone Lightning and JTAG Hacking](https://media.defcon.org/DEF%20CON%2030/DEF%20CON%2030%20presentations/stacksmashing%20-%20The%20hitchhackers%20guide%20to%20iPhone%20Lightning%20%26%20JTAG%20hacking.pdf)
- [Debugging AVR Microcontrollers Through JTAG](https://hev0x.github.io/posts/debugging-avr-with-atmelice-and-gdb/)

#### SWD (Serial Wire Debug)

- [SWD Protocol Overview - HardBreak Wiki](https://www.hardbreak.wiki/hardware-hacking/interface-interaction/jtag-swd/swd)
- [Unveiling Vulnerabilities: Exploring SWD Attack Surface in Hardware](https://web.archive.org/web/2024/https://redfoxsec.com/blog/unveiling-vulnerabilities-exploring-swd-attack-surface-in-hardware/)
- [Introduction to ARM Serial Wire Debug Protocol](https://developer.arm.com/documentation/ihi0031/a/The-Serial-Wire-Debug-Port--SW-DP-/Introduction-to-the-ARM-Serial-Wire-Debug--SWD--protocol)
- [Serial Wire Debug and CoreSight Architecture](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imxrt/4786/2/Serial_Wire_Debug.pdf)
- [LibSWD - Serial Wire Debug Open Library](https://github.com/cederom/LibSWD)
- [Hardware Hacking and Exploitation Bootcamp - SWD](https://happeningnext.com/event/hardware-hacking-and-exploitation-bootcamp-eid4sntq7lbas1)

#### SPI

- [Hardware Hacking 101: Identifying and Dumping eMMC Flash](https://www.riverloopsecurity.com/blog/2020/03/hw-101-emmc/)
- [Dumping Firmware from Router Using Bus Pirate - SPI](https://www.iotpentest.com/2019/06/dumping-firmware-from-device-using.html)
- [Extracting Flash Memory over SPI](https://web.archive.org/web/2023/https://akimbocore.com/article/extracting-flash-memory-over-spi/)
- [Extracting Firmware from Embedded Devices (SPI NOR Flash)](https://www.youtube.com/watch?v=nruUuDalNR0)
- [How to Flash Chip of a Router with a Programmer](https://www.youtube.com/watch?v=fbt4OJXJdOc)
- [TPM 2.0: Extracting Bitlocker Keys Through SPI](https://lucasteske.dev/2024/01/tpm2-bitlocker-keys)

#### I2C

- [IoT Security Part 16: Hardware Attack Surface I2C](https://payatu.com/masterclass/iot-security-part-16-101-hardware-attack-surface-i2c/)
- [I2C Exploitation - HackTricks](https://book.hacktricks.xyz/todo/hardware-hacking/i2c)
- [Non-invasive I2C Hardware Trojan Attack Vector (PDF)](https://hal.science/hal-03703165/document)
- [Hardware Hacking: I2C Injection with Bus Pirate](https://www.rockfishsec.com/2014/09/hardware-hacking-i2c-injection-with-bus.html)
- [Safeguarding SPI, I2C, and I3C Protocols](https://ez.analog.com/ez-blogs/b/engineering-mind/posts/do-your-embedded-systems-safeguard-against-threats-to-spi-i2c-and-i3c)

#### TPM

- [Introduction to TPM (Trusted Platform Module)](https://sergioprado.blog/introduction-to-tpm-trusted-platform-module/)
- [Trusted Platform Module Security Defeated in 30 Minutes](https://arstechnica.com/gadgets/2021/08/how-to-go-from-stolen-pc-to-network-intrusion-in-30-minutes/)

### Memory Extraction

#### eMMC

- [eMMC Protocol](https://prodigytechno.com/emmc-protocol/)
- [RPMB: A Secret Place Inside the eMMC](https://sergioprado.blog/rpmb-a-secret-place-inside-the-emmc/)
- [eMMC Data Recovery from Damaged Smartphone](https://dangerouspayload.com/2018/10/24/emmc-data-recovery-from-damaged-smartphone/)
- [Unleash Your Smart-Home Devices: Vacuum Cleaning Robot Hacking](https://media.ccc.de/v/34c3-9147-unleash_your_smart-home_devices_vacuum_cleaning_robot_hacking)
- [Hands-On IoT Hacking: Rapid7 at DEF CON 30](https://www.rapid7.com/blog/post/2022/10/18/hands-on-iot-hacking-rapid7-at-def-con-30-iot-village-part-1/)

### Side-Channel and Fault Injection

#### Fundamentals

- [Side Channel Attacks - Yifan Lu](https://yifan.lu/)
- [Attacks on Implementations of Secure Systems](https://github.com/Yossioren/AttacksonImplementationsCourseBook)
- [Fuzzing, Binary Analysis, IoT Security Collection](https://github.com/0xricksanchez/paper_collection)

#### Glitching Attacks

- [NAND Glitching Attack on Wink Hub](https://www.brettlischalk.com/posts/nand-glitching-wink-hub-for-root)
- [Voltage Glitching with Crowbars Tutorial](https://chipwhisperer.readthedocs.io/en/latest/tutorials.html)
- [Voltage Glitching Attack using iCEstick Glitcher](https://www.youtube.com/watch?v=FVUhVewFmxw)
- [FPGA Glitching and Side Channel Attacks - Samy Kamkar](https://www.youtube.com/watch?v=oGndiX5tvEk)
- [Hardware Power Glitch Attack - rhme2](https://www.youtube.com/watch?v=6Pf3pY3GxBM)
- [Keys in Flash - Glitching AES Keys from Arduino](https://srfilipek.medium.com/keys-in-a-flash-3e984d0de54b)
- [Implementing Practical Electrical Glitching Attacks](https://blackhat.com/docs/eu-15/materials/eu-15-Giller-Implementing-Electrical-Glitching-Attacks.pdf)
- [How to Voltage Fault Injection](https://www.synacktiv.com/publications/how-to-voltage-fault-injection)
- [Glitcher Part 1 - Reproducible Voltage Glitching on STM32 Microcontrollers](https://sec-consult.com/blog/detail/secglitcher-part-1-reproducible-voltage-glitching-on-stm32-microcontrollers/)
- [STM32L05 Voltage Glitching](https://blog.syss.com/posts/voltage-glitching-the-stm32l05-microcontroller/)

#### Power Analysis

- [Breaking AES with ChipWhisperer](https://www.youtube.com/watch?v=FktI4qSjzaE)
- [ChipWhisperer Wiki](https://chipwhisperer.readthedocs.io/)
- [Rowhammer Bit Flips to Steal Crypto Keys](https://arstechnica.com/information-technology/2019/06/researchers-use-rowhammer-bitflips-to-steal-2048-bit-crypto-key/)

#### Other Microcontrollers

- [Dumping the Amlogic A113X Bootrom](https://haxx.in/posts/dumping-the-amlogic-a113x-bootrom/)
- [Retreading The AMLogic A113X TrustZone Exploit Process](https://boredpentester.com/retreading-the-amlogic-a113x-trustzone-exploit-process/)
- [Reverse Engineering an Unknown Microcontroller](https://dmitry.gr/?r=05.Projects&proj=30.%20Reverse%20Engineering%20an%20Unknown%20Microcontroller)
- [Hacking Microcontroller Firmware Through a USB](https://securelist.com/hacking-microcontroller-firmware-through-a-usb/89919/)
- [There's A Hole In Your SoC: Glitching The MediaTek BootROM](https://research.nccgroup.com/2020/10/15/theres-a-hole-in-your-soc-glitching-the-mediatek-bootrom/)

### PCIe and DMA Attacks

- [A Practical Tutorial on PCIe for Total Beginners on Windows - Part 1](https://ctf.re/windows/kernel/pcie/tutorial/2023/02/14/pcie-part-1/)
- [A Practical Tutorial on PCIe for Total Beginners on Windows - Part 2](https://ctf.re/kernel/pcie/tutorial/dma/mmio/tlp/2024/03/26/pcie-part-2/)
- [PCIe DMA Attack against a Secured Jetson Nano (CVE-2022-21819)](https://www.thegoodpenguin.co.uk/blog/pcie-dma-attack-against-a-secured-jetson-nano-cve-2022-21819/)

### Rowhammer Attacks

- [GPUBreach: GPU Rowhammer to Privilege Escalation (2026)](https://gpubreach.ca)
- [GPUThor: Rowhammer on ECC-Protected NVIDIA GPUs (2026)](https://www.gputhor.com/)
- [MChammer: Rowhammer Countermeasures on DDR5 (2026)](https://www.intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2026-11-16-002.html)
- [Phoenix: Rowhammer on DDR5 (2025)](https://comsec.ethz.ch/research/dram/phoenix/)
- [Blacksmith: Scalable Rowhammering in the Frequency Domain (2021)](https://comsec.ethz.ch/research/dram/blacksmith/)
- [TRRespass: Many-Sided Rowhammer on DDR4 (2020)](https://www.vusec.net/projects/trrespass/)
- [RAMBleed (2019)](https://rambleed.com/)
- [Drammer: Deterministic Rowhammer on Mobile Platforms (2016)](https://vvdveen.com/publications/drammer.pdf)
- [Exploiting the DRAM Rowhammer Bug to Gain Kernel Privileges (2015)](https://projectzero.google/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)
- [Flipping Bits in Memory Without Accessing Them (2014)](https://people.inf.ethz.ch/omutlu/pub/dram-row-hammer_isca14.pdf)

### CPU Microarchitectural Attacks

- [GhostWrite: RISC-V XuanTie CPU Bug (2024)](https://ghostwriteattack.com/)
- [Hertzbleed (2022)](https://www.hertzbleed.com/)
- [Retbleed (2022)](https://comsec.ethz.ch/research/microarch/retbleed/)
- [RIDL and Fallout (Microarchitectural Data Sampling) (2019)](https://mdsattacks.com/)
- [Meltdown (2018)](https://meltdownattack.com/)
- [Spectre Attacks: Exploiting Speculative Execution (2018)](https://spectreattack.com/)

### Vendor Chip Vulnerabilities

#### Apple

- [ACE up the Sleeve: Apple USB-C Controller (2024)](https://media.ccc.de/v/38c3-ace-up-the-sleeve-hacking-into-apple-s-new-usb-c-controller)
- [GoFetch (2024)](https://gofetch.fail/)
- [Operation Triangulation: Undocumented Apple SoC MMIO (2023)](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/)
- [PACMAN: Bypassing Pointer Authentication on Apple M1 (2022)](https://pacmanattack.com/)
- [M1RACLES: Apple M1 Covert Channel (2021)](https://m1racles.com/)
- [checkm8 (2019)](https://kb.cert.org/vuls/id/941987/)

#### AMD

- [Mior: Device-as-Memory Attack on AMD SEV-SNP (2026)](https://xca-attacks.github.io/mior/)
- [StackWarp: AMD SEV-SNP Stack Pointer Manipulation (2026)](https://stackwarpattack.com/)
- [EntrySign: AMD Microcode Signature Bypass (2025)](https://bughunters.google.com/blog/5424842357473280/zen-and-the-art-of-microcode-hacking)
- [BadRAM: Memory Aliasing Against AMD SEV-SNP (2024)](https://badram.eu/)
- [Sinkclose: AMD SMM Lock Bypass (2024)](https://www.ioactive.com/event/def-con-talk-amd-sinkclose-universal-ring-2-privilege-escalation/)
- [Zenbleed (2023)](https://lock.cmpxchg8b.com/zenbleed.html)
- [One Glitch to Rule Them All: AMD SEV (2021)](https://arxiv.org/abs/2108.04575)
- [AMD PSP fTPM Remote Code Execution via Crafted EK Certificate (2018)](https://seclists.org/fulldisclosure/2018/Jan/12)

#### Intel

- [DDRop: Dropping DDR5 Writes (2026)](https://ddropattack.eu/)
- [TEE.fail: DDR5 Bus Interposition (2025)](https://tee.fail/)
- [Downfall (Gather Data Sampling) (2023)](https://downfall.page/)
- [AEPIC Leak (2022)](https://aepicleak.com/)
- [VoltPillager: Hardware Fault Injection on Intel SGX (2021)](https://www.usenix.org/conference/usenixsecurity21/presentation/chen-zitai)
- [LVI: Load Value Injection (2020)](https://lviattack.eu/)
- [PLATYPUS: Power Side Channels from Software (2020)](https://platypusattack.com/)
- [Plundervolt (2019)](https://plundervolt.com/)
- [Foreshadow (L1 Terminal Fault) (2018)](https://foreshadowattack.eu/)
- [Running Unsigned Code in Intel Management Engine (2017)](https://www.blackhat.com/docs/eu-17/materials/eu-17-Goryachy-How-To-Hack-A-Turned-Off-Computer-Or-Running-Unsigned-Code-In-Intel-Management-Engine.pdf)
- [The Memory Sinkhole (2015)](https://github.com/xoreaxeaxeax/sinkhole)

#### NXP

- [A Side Journey to Titan (2021)](https://ninjalab.io/a-side-journey-to-titan/)
- [Breaking Code Read Protection on NXP LPC Microcontrollers (2017)](https://recon.cx/2017/brussels/resources/slides/RECON-BRX-2017-Breaking_CRP_on_NXP_LPC_Microcontrollers_slides.pdf)
- [High Assurance Boot Vulnerabilities in NXP i.MX (2017)](https://blog.quarkslab.com/vulnerabilities-in-high-assurance-boot-of-nxp-imx-microprocessors.html)

#### Secure Elements and TPM

- [EUCLEAK: Side Channel on Infineon Secure Elements (2024)](https://ninjalab.io/eucleak/)
- [faulTPM: Exposing AMD fTPMs' Deepest Secrets (2023)](https://arxiv.org/abs/2304.14717)
- [TPM-FAIL (2019)](https://tpm.fail/)
- [ROCA: Weak RSA Keys from Infineon Chips (2017)](https://crocs.fi.muni.cz/public/papers/rsa_ccs17)
- [Deconstructing a 'Secure' Processor (2010)](https://www.blackhat.com/presentations/bh-dc-10/Tarnovsky_Chris/BlackHat-DC-2010-Tarnovsky-DASP-slides.pdf)

#### Other SoC and MCU

- [RP2350 Secure Boot Hacking Challenge (2025)](https://www.usenix.org/conference/woot25/presentation/muench)
- [Glitched on Earth: Starlink User Terminal Modchip (2022)](https://github.com/KULeuven-COSIC/Starlink-FI)
- [Thrangrycat: Defeating Cisco Trust Anchor (2019)](https://thrangrycat.com/)
- [wallet.fail: Hacking Hardware Wallets (2018)](https://wallet.fail/)
- [CLKSCREW (2017)](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/tang)
- [Breakthrough Silicon Scanning Discovers Backdoor in Military Chip (2012)](https://www.cl.cam.ac.uk/~sps32/ches2012-backdoor.pdf)
- [Power Analysis Attacks on Xilinx Virtex-II Pro Bitstream Encryption (2011)](https://eprint.iacr.org/2011/390)
- [Xbox 360 Reset Glitch Hack (2011)](https://free60.org/Hacks/Reset_Glitch_Hack/)
- [Console Hacking 2010: PS3 Epic Fail (2010)](https://media.ccc.de/v/27c3-4087-en-console_hacking_2010)
- [ESP32 Secure Boot Bypass via Voltage Glitching (2019)](https://limitedresults.com/results/pwn-the-esp32-secure-boot)
- [nRF52 APPROTECT Bypass](https://www.cnx-software.com/2020/06/15/nordic-semi-nrf52-wisocs-are-susceptible-to-debug-resurrection-using-approtect-bypass/)
- [Qualcomm Snapdragon BootROM Vulnerability (2026)](https://www.kaspersky.com/about/press-releases/kaspersky-discovers-vulnerability-in-qualcomm-snapdragon-chips-that-can-lead-to-data-loss-device-compromise)
- [Qualcomm EDL Mode Exploitation (2018)](https://github.com/bkerler/edl)
- [Extracting Qualcomm's KeyMaster Keys (2016)](https://bits-please.blogspot.com/2016/06/extracting-qualcomms-keymaster-keys.html)
- [STM32 F0/F1 Read-out Protection Bypasses (2017)](https://www.usenix.org/system/files/conference/woot17/woot17-paper-obermaier.pdf)


---

## Wireless Protocols

### RF Fundamentals

- [Complete Course in Software Defined Radio - Michael Ossmann](https://greatscottgadgets.com/sdr/)
- [Understanding Radio](https://www.taitradioacademy.com/lessons/introduction-to-radio-communications-principals/)
- [Introduction to Software Defined Radio](https://www.allaboutcircuits.com/technical-articles/introduction-to-software-defined-radio/)
- [Introduction to GNU Radio Companion](https://wiki.gnuradio.org/index.php/Guided_Tutorial_GRC)
- [Creating a Flow Graph in GNU Radio Companion](https://blog.didierstevens.com/2017/09/19/quickpost-creating-a-simple-flow-graph-with-gnu-radio-companion/)
- [Analyzing Radio Signals 433MHz](https://www.rtl-sdr.com/analyzing-433-mhz-transmitters-rtl-sdr/)
- [Recording Specific Radio Signals](https://www.rtl-sdr.com/freqwatch-rtl-sdr-frequency-scanner-recorder/)
- [Replay Attacks with Raspberry Pi and rpitx](https://www.rtl-sdr.com/tutorial-replay-attacks-with-an-rtl-sdr-raspberry-pi-and-rpitx/)
- [Reverse Engineering a Car Key Fob Signal](https://0x44.cc/radio/2024/03/13/reversing-a-car-key-fob-signal.html)
- [GRCON 2021 - Capture the Signal](https://blog.tclaverie.eu/posts/grcon-2021---capture-the-signal/)

### Bluetooth / BLE

#### Fundamentals

- [Awesome Bluetooth Security](https://github.com/engn33r/awesome-bluetooth-security)
- [Traffic Engineering in a Bluetooth Piconet](https://www.diva-portal.org/smash/record.jsf?pid=diva2%3A833159)
- [BLE Characteristics: A Beginner's Tutorial](https://devzone.nordicsemi.com/nordic/short-range-guides/b/bluetooth-low-energy/posts/ble-characteristics-a-beginners-tutorial)
- [Intro to Bluetooth Low Energy (PDF)](https://daskalakispiros.com/files/Ebooks/Intro+to+Bluetooth+Low+Energy+v1.1.pdf)
- [Bluetooth LE Security Study Guide](https://www.bluetooth.com/bluetooth-resources/le-security-study-guide/)
- [Reverse Engineering BLE Devices](https://reverse-engineering-ble-devices.readthedocs.io/en/latest/)
- [My Journey Towards Reverse Engineering a Smart Band - Bluetooth-LE RE](https://medium.com/@arunmag/my-journey-towards-reverse-engineering-a-smart-band-bluetooth-le-re-d1dea00e4de2)

#### Exploitation Techniques

- [Intel Edison as Bluetooth LE Exploit Box](https://medium.com/@arunmag/intel-edison-as-bluetooth-le-exploit-box-a63e4cad6580)
- [Reverse Engineering and Exploiting a Smart Massager](https://medium.com/@arunmag/how-i-reverse-engineered-and-exploited-a-smart-massager-ee7c9f21bf33)
- [I Hacked MiBand 3](https://medium.com/@yogeshojha/i-hacked-xiaomi-miband-3-and-here-is-how-i-did-it-43d68c272391)
- [GATTacking Bluetooth Smart Devices](https://securing.pl/en/gattacking-bluetooth-smart-devices-introducing-a-new-ble-proxy-tool/index.html)
- [Examining the August Smart Lock](https://blog.quarkslab.com/examining-the-august-smart-lock.html)
- [Practical Introduction to BLE GATT Reverse Engineering](https://jcjc-dev.com/2023/03/19/reversing-domyos-el500-elliptical/)
- [MojoBox - Yet Another Not So Smartlock](https://mandomat.github.io/2023-03-15-testing-mojobox-security/)
- [Bluetooth Smartlocks](https://www.getkisi.com/blog/smart-locks-hacked-bluetooth-ble)
- [Bluetooth Beacon Vulnerability](https://www.beaconzone.co.uk/blog/category/security/)
- [Denial of Pleasure: Attacking Unusual BLE Targets with a Flipper Zero](https://www.whid.ninja/blog/denial-of-pleasure-attacking-unusual-ble-targets-with-a-flipper-zero)
- [Grand Theft Auto: A peek of BLE relay attack](https://rollingpwn.github.io/BLE-Relay-Aattck/)
- [How I Hacked Smart Lights: CVE-2022-47758](https://pwning.tech/cve-2022-47758/)

#### Vulnerability Research

- [Finding Bugs in Bluetooth](https://bluetooth.lol/)
- [Sweyntooth Vulnerabilities](https://asset-group.github.io/disclosures/sweyntooth/)
- [BrakTooth: Causing Havoc on Bluetooth Link Manager](https://asset-group.github.io/disclosures/braktooth/)
- [BLUFFS: Bluetooth Forward and Future Secrecy Attacks (CVE-2023-24023)](https://github.com/francozappa/bluffs)
- [AirDrop Leak - Sniffing BLE Traffic from Apple Devices](https://github.com/hexway/apple_bleee)
- [BleedingTooth: Linux Bluetooth Zero-Click Remote Code Execution](https://google.github.io/security-research/pocs/linux/bleedingtooth/writeup.html)
- [BRAKTOOTH: Causing Havoc on Bluetooth Link Manager (PDF)](https://asset-group.github.io/disclosures/braktooth/braktooth.pdf)
- [Norec Attack: Stripping BLE encryption from Nordic's Library (CVE-2020-15509)](https://infosecwriteups.com/norec-attack-stripping-ble-encryption-from-nordics-library-cve-2020-15509-9798ab893b95)
- [BlueDucky - HID Injection on Unpatched Android (CVE-2023-45866)](https://github.com/pentestfunctions/BlueDucky)
- [Microsoft Bluetooth Driver Spoofing - CVE-2024-21306](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-21306)
- [Bluetooth Auracast / LE Audio Security Analysis](https://www.bluetooth.com/learn-about-bluetooth/recent-enhancements/le-audio/)
- [WhisperPair: Hijacking Bluetooth Accessories via Google Fast Pair (2026)](https://whisperpair.eu/)
- [Airoha Bluetooth Headphone Takeover (2025)](https://insinuator.net/2025/12/bluetooth-headphone-jacking-full-disclosure-of-airoha-race-vulnerabilities/)
- [BLE Link-Layer Relay Attacks (2022)](https://www.nccgroup.com/research/technical-advisory-ble-proximity-authentication-vulnerable-to-relay-attacks/)
- [Method Confusion Attack on Bluetooth Pairing (2021)](https://www.sec.in.tum.de/i20/publications/method-confusion-attack-on-bluetooth-pairing)
- [BLESA: Spoofing Attacks against BLE Reconnections (2020)](https://www.usenix.org/conference/woot20/presentation/wu)
- [BLEEDINGBIT (2018)](https://www.kb.cert.org/vuls/id/317277)

#### Bluetooth Classic Vulnerabilities

- [PerfektBlue: One-Click RCE in Automotive Bluetooth Stacks (2025)](https://perfektblue.pcacybersecurity.com/)
- [BLUFFS: Bluetooth Forward and Future Secrecy Attacks (2023)](https://www.eurecom.fr/publication/7516/download/sec-publi-7516.3623066.pdf)
- [BIAS: Bluetooth Impersonation Attacks (2020)](https://francozappa.github.io/about-bias/)
- [InternalBlue: Bluetooth Controller Firmware Patching (2019)](https://arxiv.org/abs/1905.00631)
- [KNOB Attack: Key Negotiation of Bluetooth (2019)](https://knobattack.com/)
- [BlueBorne: Airborne Bluetooth Attack Chain (2017)](https://info.armis.com/rs/645-PDC-047/images/BlueBorne%20Technical%20White%20Paper_20171130.pdf)

#### Conference Talks

- [Blue2thprinting: WTF Am I Even Looking At?](https://darkmentor.com/publication/2023-11-hardweario/)
- [Open Wounds: Last 5 Years Have Left Bluetooth to Bleed](https://darkmentor.com/publication/2023-10-hacklu/)
- [Sniffing Bluetooth Through My Mask During the Pandemic](https://darkmentor.com/publication/2023-08-hitb/)

#### Tools - Software

- [Bluing - Intelligence Gathering for Bluetooth](https://github.com/fO-000/bluing)
- [BlueToolkit - Bluetooth Classic Vulnerability Testing](https://github.com/sgxgsx/BlueToolkit)
- [btproxy](https://github.com/conorpp/btproxy)
- [hcitool and bluez](https://www.pcsuggest.com/linux-bluetooth-setup-hcitool-bluez)
- [Testing with GATT Tool](https://www.jaredwolff.com/blog/get-started-with-bluetooth-low-energy/)
- [crackle - Cracking BLE Encryption](https://github.com/mikeryan/crackle)
- [bettercap](https://github.com/bettercap/bettercap)
- [GATTacker](https://github.com/securing/gattacker)
- [BTLEjack - BLE Swiss Army Knife](https://github.com/virtualabs/btlejack)
- [DEDSEC Bluetooth Exploit](https://github.com/0xbitx/DEDSEC-Bluetooth-exploit)
- [BrakTooth ESP32 PoC](https://github.com/Matheus-Garbelini/braktooth_esp32_bluetooth_classic_attacks)
- [SweynTooth BLE Attacks](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks)
- [ESP32 Bluetooth Classic Sniffer](https://github.com/Matheus-Garbelini/esp32_bluetooth_classic_sniffer)
- [Bluetooth Hacking Collection](https://github.com/zedxpace/bluetooth-hacking-)

#### Tools - Hardware

- [nRF52840 Dongle](https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle)
- [Ubertooth One](https://github.com/greatscottgadgets/ubertooth/wiki/Ubertooth-One)
- [CSR 4.0 Bluetooth Dongle](https://www.amazon.in/GENERIC-Ultra-Mini-Bluetooth-Dongle-Adapter/dp/B0117H7GZ6/)
- [ESP32](https://www.espressif.com/en/products/hardware/esp32/overview)
- [Sena UD100](https://web.archive.org/web/2020/http://www.senanetworks.com/ud100-g03.html)
- [ESP-WROVER-KIT](https://www.digikey.in/en/products/detail/espressif-systems/ESP-WROVER-KIT-VB/8544301)

#### Tools

- [ice9-bluetooth-sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer)
- [InternalBlue - Bluetooth Experimentation Framework](https://github.com/seemoo-lab/internalblue)

#### Hacking Bluetooth Coffee Machines

- [Hacking Bluetooth to Brew Coffee from GitHub Actions - Part 1](https://grack.com/blog/2022/12/01/hacking-bluetooth-to-brew-coffee-on-github-actions-part-1/)
- [Hacking Bluetooth to Brew Coffee from GitHub Actions - Part 2](https://grack.com/blog/2022/12/02/hacking-bluetooth-to-brew-coffee-on-github-actions-part-2/)
- [Hacking Bluetooth to Brew Coffee from GitHub Actions - Part 3](https://grack.com/blog/2022/12/04/hacking-bluetooth-to-brew-coffee-on-github-actions-part-3/)

### Zigbee / Z-Wave

#### Fundamentals

- [Introduction and Protocol Overview](http://www.informit.com/articles/article.aspx?p=1409785)
- [ZigBee and Z-Wave Security Brief](http://www.riverloopsecurity.com/blog/2018/05/zigbee-zwave-part1/)
- [Hacking ZigBee Networks](https://www.infosecinstitute.com/resources/hacking/hacking-zigbee-networks/)

#### Exploitation

- [Hacking IoT Devices with Attify Zigbee Framework](https://blog.attify.com/hack-iot-devices-zigbee-sniffing-exploitation/)
- [Zigator: Analyzing Security of Zigbee-Enabled Smart Homes](https://mews.sv.cmu.edu/papers/wisec-20.pdf)
- [Security Analysis of Zigbee with Zigator and GNU Radio](https://mews.sv.cmu.edu/research/zigator/testbed-grcon2020-slides.pdf)
- [Low-Cost ZigBee Selective Jamming](https://www.bastibl.net/reactive-zigbee-jamming/)
- [IoT Goes Nuclear: Creating a ZigBee Chain Reaction (2017)](https://eyalro.net/project/iotworm.html)
- [ZigBee Exploited: The Good, the Bad, and the Ugly (2015)](https://www.blackhat.com/docs/us-15/materials/us-15-Zillner-ZigBee-Exploited-The-Good-The-Bad-And-The-Ugly-wp.pdf)

#### Tools - Software

- [Killerbee](https://github.com/riverloopsec/killerbee)
- [ZigDiggity](https://github.com/BishopFox/zigdiggity)
- [Zigator](https://github.com/akestoridis/zigator)
- [Z3sec](https://github.com/IoTsec/Z3sec)
- [zigbear](https://github.com/philippnormann/zigbear)

#### Tools - Hardware

- [ApiMote](https://www.riverloopsecurity.com/projects/apimote/)
- [RaspBee](https://phoscon.de/en/raspbee/)
- [ATUSB IEEE 802.15.4 Adapter](http://shop.sysmocom.de/products/atusb)
- [USRP](https://www.ettus.com/products/)

### LoRa / LoRaWAN

- [LoRaWAN Security Overview - Tektelic](https://tektelic.com/expertise/lorawan-security/)
- [Security Vulnerabilities in LoRaWAN](https://www.cyber-threat-intelligence.com/publications/IoTDI2018-LoraWAN.pdf)
- [Low Powered and High Risk: Attacks on LoRaWAN Devices](https://www.trendmicro.com/en_us/research/21/a/Low-Powered-but-High-Risk-Evaluating-Possible-Attacks-on-LoRaWAN-Devices.html)
- [LAF - LoRaWAN Auditing Framework](https://github.com/IOActive/laf)
- [ChirpOTLE - LoRaWAN Security Framework](https://github.com/seemoo-lab/chirpotle)

#### Fundamentals

- [LoRaWAN Security Survey - ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S2542660520301359)
- [LoRaWAN - Wikipedia](https://en.wikipedia.org/wiki/LoRa)

#### Exploitation

- [Millions of Devices Using LoRaWAN Exposed - SecurityWeek](https://www.securityweek.com/millions-devices-using-lorawan-exposed-hacker-attacks/)
- [Do You Blindly Trust LoRaWAN Networks? - IOActive](https://www.ioactive.com/do-you-blindly-trust-lorawan-networks-for-iot/)
- [LoRaWAN Encryption Keys Easy to Crack - Threatpost](https://threatpost.com/lorawan-encryption-keys-easy-to-crack-jeopardizing-security-of-iot-networks/152276/)
- [LoPT: LoRa Penetration Testing Tool (PDF)](https://www.ijitee.org/wp-content/uploads/papers/v8i9S2/I10810789S219.pdf)
- [LoRaWAN Networks Susceptible to Hacking (with LoRaWAN Auditing Framework) (2020)](https://ioactive.com/wp-content/uploads/2025/05/LoRaWAN-Networks-Susceptible-to-Hacking-v1.pdf)

#### Tools

- [LoRa Craft - Packet Interception](https://github.com/PentHertz/LoRa_Craft)
- [Open Source LoRaWAN Hacking Tool](https://www.thethingsnetwork.org/forum/t/open-source-tool-for-hacking-auditing-and-monitoring-lorawan-networks/31185)
- [LoRaWAN Hackaday Projects](https://hackaday.com/tag/lorawan/)

### Matter / Thread

#### Fundamentals

- [Matter Standard - CSA-IoT](https://csa-iot.org/all-solutions/matter/)
- [Matter Protocol Wikipedia](https://en.wikipedia.org/wiki/Matter_%28standard%29)
- [Matter Protocol Complete Guide 2025](https://thinkrobotics.com/blogs/learn/matter-protocol-explained-for-smart-homes-complete-guide-2025)
- [How to Secure Smart Home Devices with Matter](https://www.iot-now.com/2022/07/12/122292-how-to-secure-smart-home-devices-with-the-matter-standard/)
- [Smart Home Device Solutions for Matter - DigiCert](https://www.digicert.com/solutions/security-solutions-for-matter-devices)

#### Security Research

- [Security Vulnerabilities and Attack Scenarios in Smart Home with Matter](https://www.ndss-symposium.org/wp-content/uploads/2024/07/sdiotsec2024-48-paper.pdf)
- [Trust Matters: Uncovering Vulnerabilities in Matter Protocol - Nozomi](https://www.nozominetworks.com/blog/trust-matters-uncovering-vulnerabilities-in-the-matter-protocol)
- [Matter over Thread Security](https://sensereo.com/community/matter-over-thread-security-how-safe-is-your-smart-home-network/)
- [State-of-the-Art Review on IoT Wireless PAN Protocol Security](https://www.mdpi.com/2073-8994/12/4/579)
- [Matter Smart Home - Krasamo](https://www.krasamo.com/matter-smart-home/)
- [Threadbare: Practical Attacks on Thread Networks (Black Hat USA 2024)](https://www.blackhat.com/us-24/briefings/schedule/#threadbare-practical-attacks-on-thread-networks-39616)
- [Matter Specification 1.3 - Connectivity Standards Alliance](https://csa-iot.org/developer-resource/specifications-download-request/)
- [Thread Group Security Analysis](https://www.threadgroup.org/Portals/0/documents/support/ThreadCommissioningWhitePaper_2120.pdf)
- [MaDoS: Matter DoS Attacks via Secure Channel Status Reports (2026)](https://s3.eurecom.fr/docs/asiaccs26_zohdi.pdf)
- [ThreadFuzzer: Fuzzing the Thread Mesh Protocol (2025)](https://arxiv.org/abs/2511.17283)
- [Seamlessly Insecure: Uncovering Outsider Access Risks in AiDot-Controlled Matter Devices (2024)](https://safe-things-2024.github.io/accepted_papers/safethings24-final16.pdf)
- [Z-Shave: Z-Wave S2 Downgrade Attack (2018)](https://pentestpartners.com/security-blog/z-shave-exploiting-z-wave-downgrade-attacks)
- [Honey, I'm Home - Hacking Z-Wave Home Automation Systems (2013)](https://web.archive.org/web/20240912064131/https://sensepost.com/cms/resources/conferences/2013/bh_zwave/Security%20Evaluation%20of%20Z-Wave_WP.pdf)

### Cellular (GSM/LTE/5G)

- [Awesome Cellular Hacking](https://github.com/W00t3k/Awesome-Cellular-Hacking/)
- [Introduction to GSM Security](http://www.pentestingexperts.com/introduction-to-gsm-security/)
- [Breaking LTE on Layer Two](https://alter-attack.net/)
- [5Ghoul - 5G NR Attacks and Fuzzing](https://github.com/asset-group/5ghoul-5g-nr-attacks)
- [Exploiting CSN.1 Bugs in MediaTek Basebands](https://labs.taszk.io/articles/post/mtk_baseband_csn1_exploitation/)
- [SIM Hijacking](https://sensepost.com/blog/2022/sim-hijacking/)
- [SigPloit - Telecom Signaling Exploitation Framework](https://github.com/SigPloiter/SigPloit)
- [LTE Sniffer](https://github.com/SysSec-KAIST/LTESniffer)
- [5G NR Jamming, Spoofing and Sniffing](https://github.com/aligungr/UERANSIM)
- [LTrack: Stealthy Tracking of Mobile Phones in LTE](https://www.usenix.org/conference/usenixsecurity22/presentation/kotuliak)
- [Open5GS - Open Source 5G/4G Core](https://github.com/open5gs/open5gs)
- [SCAT - Signaling Collection and Analysis Tool for Cellular](https://github.com/fgsect/scat)

#### Fundamentals

- [GSM Security Part 2](https://web.archive.org/web/2020/https://www.ehacking.net/2011/02/gsm-security-2.html)
- [What is Base Transceiver Station](https://en.wikipedia.org/wiki/Base_transceiver_station)
- [Introduction to SS7 Signaling](https://www.patton.com/whitepapers/Intro_to_SS7_Tutorial.pdf)
- [SS7 Network Architecture](https://youtu.be/pg47dDUL1T0)
- [Introduction to SIGTRAN](https://www.youtube.com/watch?v=XUY6pyoRKsg)

#### Exploitation

- [How to Build Your Own Rogue GSM BTS](https://l33t.gg/how-to-build-a-rogue-gsm-bts/)
- [GSM Vulnerabilities with USRP B200](https://ieeexplore.ieee.org/document/7581461/)
- [Security Testing 4G (LTE) Networks](https://web.archive.org/web/2018/https://labs.mwrinfosecurity.com/assets/BlogFiles/mwri-44con-lte-presentation-2012-09-11.pdf)
- [Case Study of SS7/SIGTRAN Assessment](https://nullcon.net/website/archives/pdf/goa-2017/case-study-of-SS7-sigtran.pdf)
- [5Ghoul: 5G NR Attacks on Qualcomm and MediaTek Modems (2023)](https://asset-group.github.io/disclosures/5ghoul/)
- [IMP4GT: Impersonation Attacks in 4G Networks (2020)](https://imp4gt-attacks.net/)
- [ReVoLTE: Eavesdropping Encrypted VoLTE Calls (2020)](https://revolte-attack.net/)
- [Wideband GSM Sniffing (2010)](https://events.ccc.de/congress/2010/Fahrplan/events/4208.en.html)

#### Tools

- [ss7MAPer - SS7 Pentesting Toolkit](https://n0where.net/ss7-pentesting-toolkit-ss7maper)
- [Fake BTS Detector (SCL-8521)](https://www.shoghicom.com/fake-bts-detector.php)

### NFC/RFID

- [Awesome RFID/NFC Security Talks](https://github.com/doegox/awesome-rfid-talks)
- [RFID Discord Group](https://discord.gg/Z43TrcVyPr)
- [SoK: Security of EMV Contactless Payment Systems](https://arxiv.org/pdf/2504.12812)
- [NFC Relay Attack on Tesla Model Y](https://act-on.ioactive.com/acton/attachment/34793/f-6460b49e-1afe-41c3-8f73-17dc14916847/1/-/-/-/-/NFC-relay-TESlA_JRoriguez.pdf)
- [MIFARE Classic: Static Encrypted Nonce Variant and Hardware Backdoors (2024)](https://blog.quarkslab.com/mifare-classic-static-encrypted-nonce-and-backdoors.html)
- [Unsaflok: Forging Master Keys for Saflok Hotel Locks (2024)](https://www.unsaflok.com/)
- [Dismantling iClass and iClass Elite (2012)](https://www.cs.ru.nl/~rverdult/Dismantling_iClass_and_iClass_Elite-ESORICS_2012.pdf)
- [Dismantling MIFARE Classic (2008)](https://sos.cs.ru.nl/applications/rfid/2008-esorics.pdf)

### DECT (Digital Enhanced Cordless Telecommunications)

- [Real Time Interception of DECT Cordless Telephone](https://www.youtube.com/watch?v=MDF1eUvOte0)
- [Eavesdropping on Unencrypted DECT Voice Traffic](https://www.youtube.com/watch?v=WBvYsXrs3DI)
- [Decoding DECT Voice Traffic: In-depth Explanation](https://www.youtube.com/watch?v=oiMkirm_xfY)

---

### Wi-Fi

#### Protocol Vulnerabilities

- [Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues](https://papers.mathyvanhoef.com/usenix2023-wifi.pdf)
- [Man-in-the-Middle Attacks without Rogue AP: When WPAs Meet ICMP Redirects](https://csis.gmu.edu/ksun/publications/WiFi_Interception_SP23.pdf)
- [WPAxFuzz: Sniffing Out Vulnerabilities in Wi-Fi Implementations](https://www.mdpi.com/2410-387X/6/4/53/)
- [Untangling the Knot: Breaking Access Control in Home Wireless Mesh Networks](https://www.cs.ucr.edu/%7Ezhiyunq/pub/ccs24_wireless_mesh.pdf)

#### Exploitation

- [Over The Air: Exploiting Broadcom's Wi-Fi Stack (Part 1)](https://googleprojectzero.blogspot.com/2017/04/over-air-exploiting-broadcoms-wi-fi_4.html)
- [Over The Air: Exploiting Broadcom's Wi-Fi Stack (Part 2)](https://googleprojectzero.blogspot.com/2017/04/over-air-exploiting-broadcoms-wi-fi_11.html)
- [Over The Air: Exploiting The Wi-Fi Stack on Apple Devices](https://googleprojectzero.blogspot.com/2017/10/over-air-vol-2-pt-3-exploiting-wi-fi.html)
- [Reverse-engineering Broadcom wireless chipsets](https://blog.quarkslab.com/reverse-engineering-broadcom-wireless-chipsets.html)
- [Exploiting Qualcomm WLAN and Modem Over the Air](https://i.blackhat.com/USA-19/Thursday/us-19-Pi-Exploiting-Qualcomm-WLAN-And-Modem-Over-The-Air-wp.pdf)
- [Windows Wi-Fi Driver RCE Vulnerability - CVE-2024-30078](https://www.crowdfense.com/windows-wi-fi-driver-rce-vulnerability-cve-2024-30078/)
- [When a Wi-Fi SSID Gives You Root on an MT02 Repeater - Part 1](https://chocapikk.com/posts/2025/when-a-wifi-name-gives-you-root/)
- [When a Wi-Fi SSID Gives You Root on an MT02 Repeater - Part 2](https://chocapikk.com/posts/2025/when-a-wifi-name-gives-you-root-part-two/)
- [AirSnitch: Breaking Wi-Fi Client Isolation (2026)](https://www.ndss-symposium.org/ndss-paper/airsnitch-demystifying-and-breaking-client-isolation-in-wi-fi-networks/)
- [MediaTek mt_wifi: WPA2/WPA3 Authentication Bypass (2026)](https://seclists.org/oss-sec/2026/q4/1132)
- [SSID Confusion Attack (2024)](https://www.top10vpn.com/research/wifi-vulnerability-ssid/)
- [Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues (2023)](https://www.usenix.org/conference/usenixsecurity23/presentation/schepers)
- [FragAttacks: Fragmentation and Aggregation Attacks on Wi-Fi (2021)](https://www.fragattacks.com/)
- [Kr00k: WPA2 Key Reuse in Broadcom/Cypress Wi-Fi Chips (2020)](https://www.eset.com/int/kr00k/)
- [Dragonblood: Attacks on WPA3's Dragonfly Handshake (2019)](https://wpa3.mathyvanhoef.com/)
- [PMKID Attack: WPA2 Offline Cracking (2018)](https://hashcat.net/forum/thread-7717.html)
- [Broadpwn: BCM43xx Remote Code Execution (2017)](https://blog.exodusintel.com/2017/07/26/broadpwn/)
- [Brute Forcing Wi-Fi Protected Setup (2011)](https://sviehb.files.wordpress.com/2011/12/viehboeck_wps.pdf)
- [Breaking 104 Bit WEP in Less Than 60 Seconds (2007)](https://eprint.iacr.org/2007/120)

#### Reverse Engineering WiFi

- [Reverse Engineering WiFi on RISC-V BL602](https://lupyuen.github.io/articles/wifi)
- [Unveiling secrets of the ESP32: creating an open-source MAC Layer](https://zeus.ugent.be/blog/23-24/open-source-esp32-wifi-mac/)
- [Unveiling secrets of the ESP32: reverse engineering RX](https://zeus.ugent.be/blog/23-24/esp32-reverse-engineering-continued/)

### USB

- [ALL ABOUT USB-C: INTRODUCTION FOR HACKERS](https://hackaday.com/2022/12/06/usb-c-introduction-for-hackers/)
- [Hi, My Name is Keyboard](https://github.com/skysafe/reblog/blob/main/cve-2024-0230/README.md)
- [How to Weaponize the Yubikey](https://www.blackhillsinfosec.com/how-to-weaponize-the-yubikey/)
- [BadUSB: Reprogrammed USB Controllers (2014)](https://srlabs.de/blog/usb-peripherals-turn)

### UWB (Ultra-Wideband)

- [UWB Real Time Locating Systems: How Secure Radio Communications May Fail in Practice](https://uploads-ssl.webflow.com/645a4534705010e2cb244f50/64912bac55ece2717e14e84a_Nozomi-Networks-WP-UWB-Real-Time-Locating-Systems.pdf)

### TETRA

- [All cops are broadcasting: TETRA under scrutiny](https://uploads-ssl.webflow.com/64a2900ed5e9bb672af9b2ed/64d42fcc2e3fdcf3d323f3d9_All_cops_are_broadcasting_TETRA_under_scrutiny.pdf)
- [TETRA:BURST - Five Vulnerabilities in TETRA Standard (Midnight Blue)](https://tetraburst.com/)
- [TETRA:BURST 2:ELECTRIC BOOGALOO - End-to-End Encryption Broken (BlackHat USA 2025)](https://www.blackhat.com/us-25/briefings/schedule/index.html#tetraburst)
- [TETRA Decoder - Open Source TETRA Receiver](https://github.com/sq5bpf/telive)
- [Practical TETRA Sniffing with SDR](https://github.com/sq5bpf/osmo-tetra-sq5bpf)

---

## Firmware Security

### Fundamentals

- [Introduction to Firmware Analysis - OWASP](https://www.owasp.org/index.php/IoT_Firmware_Analysis)
- [OWASP Firmware Security Testing Methodology](https://scriptingxss.gitbook.io/firmware-security-testing-methodology/)
- [IoT Security Verification Standard (ISVS)](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS)
- [Reversing 101](https://0xinfection.github.io/reversing/)
- [Hands-on Firmware Extraction, Exploration, and Emulation](https://github.com/onekey-sec/BHEU23-firmware-workshop)

### Extraction

- [Router Analysis Part 1: UART Discovery and SPI Flash Extraction](https://wrongbaud.github.io/posts/router-teardown/)
- [Hardware Hacking Tutorial: Dumping and Reversing Firmware](https://ivanorsolic.github.io/post/hardwarehacking1/)
- [Firmware Samples - firmware.center](https://firmware.center/)
- [BasicFUN Series: Hardware Analysis / SPI Flash Extraction](https://wrongbaud.github.io/posts/BasicFUN-flashing/)
- [BasicFUN Series: Reverse Engineering Firmware / Reflashing SPI Flash](https://wrongbaud.github.io/posts/BasicFUN-rom-analysis/)
- [Retrofitting encrypted firmware is a Bad Idea](https://haxx.in/posts/wtm-wtf/)

### Static Analysis Tools

- [EMBA - Embedded Linux Firmware Analyzer](https://p4cx.medium.com/emba-b370ce503602)
- [FACT - Firmware Analysis and Comparison Tool](https://github.com/fkie-cad/FACT_core)
- [Binwalk v3](https://github.com/ReFirmLabs/binwalk)
- [fwanalyzer](https://github.com/cruise-automation/fwanalyzer)
- [fwhunt-scan - UEFI Firmware Analysis](https://github.com/binarly-io/fwhunt-scan)
- [ByteSweep](https://gitlab.com/bytesweep/bytesweep)
- [BINSEC](https://github.com/binsec/binsec)
- [unblob - Extraction Framework](https://github.com/onekey-sec/unblob)
- [Checksec.sh](https://github.com/slimm609/checksec.sh)
- [Firmware Modification Kit](https://code.google.com/archive/p/firmware-mod-kit/)

### Dynamic Analysis and Emulation

- [Firmadyne - Automated Firmware Emulation](https://github.com/firmadyne/firmadyne)
- [FirmAE - Firmware Analysis and Emulation](https://github.com/pr0v3rbs/FirmAE)
- [QEMU](https://www.qemu.org/)
- [PANDA - Architecture-Neutral Dynamic Analysis](https://github.com/panda-re/panda)
- [Avatar2 - Dynamic Firmware Analysis](https://github.com/avatartwo/avatar2)
- [Renode - Embedded Systems Emulator](https://github.com/renode/renode)
- [Unicorn Engine - CPU Emulator](https://github.com/unicorn-engine/unicorn)
- [Qiling Framework](https://github.com/qilingframework/qiling)
- [HALucinator](https://github.com/embedded-sec/halucinator)
- [FirmWire - Baseband Firmware Emulation](https://github.com/FirmWire/FirmWire)
- [SymQEMU](https://github.com/eurecom-s3/symqemu)
- [S2E - Selective Symbolic Execution](https://github.com/S2E/s2e)
- [Bochs - x86 Emulator](https://github.com/bochs-emu/Bochs)
- [SAME70 Emulator](https://www.0x01team.com/sw_security/same70-emulator/)
- [Emulate Until You Make it](https://www.hexacon.fr/conference/speakers/#draytek)

#### Emulation Tutorials

- [Firmware Emulation with QEMU](https://www.youtube.com/watch?v=G0NNBloGIvs)
- [Emulating ARM Router Firmware - Azeria Labs](https://azeria-labs.com/emulating-arm-firmware/)
- [Emulating IoT Firmware Made Easy](https://boschko.ca/qemu-emulating-firmware/)
- [IoT Binary Analysis and Emulation Part 1](https://hacklido.com/blog/529-iot-binary-analysis-emulation-part-1)
- [Cross Debugging for ARM/MIPS with QEMU](https://reverseengineering.stackexchange.com/questions/8829/cross-debugging-for-arm-mips-elf-with-qemu-toolchain)
- [QEMU + Buildroot 101](https://gitbook.seguranca-informatica.pt/arm/tools/qemu-101)
- [Simulating and Hunting Firmware Vulnerabilities with Qiling](https://blog.vincss.net/2020/12/pt007-simulating-and-hunting-firmware-vulnerabilities-with-Qiling.html)
- [Qiling and Binary Emulation for Automatic Unpacking](https://kernemporium.github.io/articles/en/auto_unpacking/m.html)
- [Debugging D-Link: Emulating Firmware and Hacking Hardware](https://www.greynoise.io/blog/debugging-d-link-emulating-firmware-and-hacking-hardware)
- [Adaptive Emulation Framework for Multi-Architecture IoT](https://www.techscience.com/cmc/v75n2/52069/pdf)
- [Automatic Firmware Emulation through Invalidity-guided Knowledge Inference](https://www.usenix.org/conference/usenixsecurity21/presentation/zhou)
- [Emulating RH850 architecture with Unicorn Engine](https://blog.quarkslab.com/emulating-rh850-architecture-with-unicorn-engine.html)
- [Icicle: A Re-designed Emulator for Grey-Box Firmware Fuzzing](https://arxiv.org/pdf/2301.13346.pdf)
- [Challenges and Pitfalls while Emulating Six Current Icelandic Household Routers](https://skemman.is/bitstream/1946/50456/1/Challenges_and_Pitfalls_while_Emulating_Six_Current_Icelandic_Household_Routers.pdf)
- [My Emulation Goes to the Moon... Until False Flag](https://retooling.io/blog/my-emulation-goes-to-the-moon-until-false-flag)
- [How to Emulate Android Native Libraries Using Qiling](https://www.appknox.com/security/how-to-emulate-android-native-libraries-using-qiling)

### OTA Update Security

#### Fundamentals

- [IoT Firmware Security and Update Mechanisms](https://www.encryptionconsulting.com/iot-firmware-security-and-update-mechanisms-a-deep-dive/)
- [Implementing OTA Updates for IoT Devices](https://www.kaaiot.com/iot-knowledge-base/implementing-over-the-air-updates-for-iot-devices)
- [Secure OTA Boot Chains and Firmware Verification](https://promwad.com/news/secure-ota-boot-chains-firmware-verification)
- [The Key to Firmware Security in Connected IoT Devices](https://www.keyfactor.com/blog/firmware-security-iot-devices/)
- [Security Considerations for OTA Updates - Stack Overflow](https://stackoverflow.blog/2020/12/14/security-considerations-for-ota-software-updates-for-iot-gateway-devices/)

#### Attack Vectors

- [Top 10 IoT Vulnerabilities - OTA Update Attacks](https://www.keyfactor.com/blog/top-10-iot-vulnerabilities-in-your-devices/)
- [Updating IoT Devices 2025: Best Practices](https://stormotion.io/blog/updating-iot-devices/)
- [Review of IoT Firmware Vulnerabilities and Auditing Techniques](https://pmc.ncbi.nlm.nih.gov/articles/PMC10821153/)

### RTOS Security

#### Zephyr RTOS

- [Zephyr RTOS GitHub](https://github.com/zephyrproject-rtos/zephyr)
- [Zephyr Vulnerabilities List](https://docs.zephyrproject.org/latest/security/vulnerabilities.html)
- [NCC Group Zephyr and MCUboot Security Assessment](https://www.nccgroup.com/us/research-blog/research-report-zephyr-and-mcuboot-security-assessment/)
- [26 Flaws in Zephyr and MCUboot](https://web.archive.org/web/2024/https://embeddedcomputing.com/technology/open-source/linux-freertos-related/another-iot-security-uh-oh-26-flaws-in-open-source-zephyr-and-mcuboot-stacks)
- [Tackling Security in Zephyr RTOS](https://www.electronicdesign.com/technologies/embedded/article/21215503/percepio-tackling-security-and-reliability-in-the-zephyr-rtos)
- [Enhancing Security with Zephyr RTOS](https://witekio.com/blog/zephyr-rtos-security/)

#### FreeRTOS

- [FreeRTOS 13 Vulnerabilities in TCP/IP Stack](https://hub.packtpub.com/freertos-affected-by-13-vulnerabilities-in-its-tcp-ip-stack/)
- [Exploiting Memory Corruption in FreeRTOS - ShmooCon](https://shmoo.gitbook.io/2016-shmoocon-proceedings/bring_it_on/01_exploiting_memory_corruption)
- [RTOS Security Analysis - USENIX](https://www.usenix.org/system/files/usenixsecurity25-shao.pdf)
- [Dynamic Vulnerability Patching for RTOS](https://www.arxiv.org/pdf/2509.10213)
- [AWS FreeRTOS Vulnerabilities](https://web.archive.org/web/2022/https://info.cgcompliance.com/blog/vulnerabilities-in-the-aws-iot-platform-you-should-know-about)

### Reverse Engineering Tools

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
- [IDA Pro](https://www.hex-rays.com/products/ida/)
- [Radare2](https://www.rada.re/n/)
- [Cutter - GUI for Radare2](https://github.com/rizinorg/cutter)
- [Binary Ninja](https://binary.ninja/)
- [GDB](https://www.gnu.org/software/gdb/)
- [RetDec - Decompiler](https://github.com/avast/retdec)
- [Diaphora - Binary Diffing](https://github.com/joxeankoret/diaphora)
- [Angr - Binary Analysis](https://github.com/angr/angr)
- [Frida - Dynamic Instrumentation](https://github.com/frida/frida)
- [Ret-sync](https://github.com/bootleg/ret-sync)
- [OllyDbg](http://www.ollydbg.de/)
- [x64dbg](https://x64dbg.com/)
- [Hopper](https://www.hopperapp.com/)
- [Immunity Debugger](https://web.archive.org/web/2022/https://www.immunityinc.com/products/debugger/)
- [PEiD](https://www.aldeid.com/wiki/PEiD)
- [Ghidriff - Ghidra Binary Diffing Engine](https://github.com/clearbluejar/ghidriff)
- [The rev.ng decompiler goes open source](https://rev.ng/blog/open-sourcing-renvg-decompiler-ui-closed-beta)
- [Intro to Cutter](https://goggleheadedhacker.com/post/intro-to-cutter)
- [pyghidra-mcp: Headless Ghidra MCP Server](https://clearbluejar.github.io/posts/pyghidra-mcp-headless-ghidra-mcp-server-for-project-wide-multi-binary-analysis/)
- [Mindshare: Using Binary Ninja API to Detect Potential Use-after-free Vulnerabilities](https://www.zerodayinitiative.com/blog/2025/3/20/mindshare-using-binary-ninja-api-to-detect-potential-use-after-free-vulnerabilities)

#### Reverse Engineering Tutorials

- [Reverse Engineering and Patching with Ghidra](https://www.coalfire.com/the-coalfire-blog/reverse-engineering-and-patching-with-ghidra)
- [Reverse Engineering with Ghidra: Breaking Firmware Encryption](https://www.youtube.com/watch?v=4urMITJKQQs)
- [Reversing Firmware with Radare](https://www.bored-nerds.com/reversing/radare/automotive/2019/07/07/reversing-firmware-with-radare.html)
- [Reversing ESP8266 Firmware](https://boredpentester.com/reversing-esp8266-firmware-part-1/)
- [Automating Binary Vulnerability Discovery with Ghidra and Semgrep](https://security.humanativaspa.it/automating-binary-vulnerability-discovery-with-ghidra-and-semgrep/)
- [Finding Bugs in Netgear Router](https://flattsecurity.medium.com/finding-bugs-to-trigger-unauthenticated-command-injection-in-a-netgear-router-psv-2022-0044-2b394fb9edc)

#### Ghidra Tutorials

- [Debugger Ghidra Class](https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs/GhidraClass/Debugger)
- [Ghidra 101: Cursor Text Highlighting](https://www.tripwire.com/state-of-security/ghidra-101-cursor-text-highlighting)
- [Ghidra 101: Decoding Stack Strings](https://www.tripwire.com/state-of-security/ghidra-101-decoding-stack-strings)
- [Extending Ghidra Part 1: Setting up a Development Environment](https://voidstarsec.com/blog/ghidra-dev-environment)
- [Expanding the Dragon: Adding an ISA to Ghidra](https://web.archive.org/web/2022/https://trenchant.io/expanding-the-dragon-adding-an-isa-to-ghidra/)
- [Ghidra nanoMIPS ISA module](https://research.nccgroup.com/2024/05/07/ghidra-nanomips-isa-module/)
- [Binary type inference in Ghidra](https://blog.trailofbits.com/2024/02/07/binary-type-inference-in-ghidra/)
- [Writing a Ghidra processor module](https://irisc-research-syndicate.github.io/2025/02/14/writing-a-ghidra-processor-module/)

### Online Assemblers

- [AZM Online ARM Assembler - Azeria Labs](https://azeria-labs.com/azm/)
- [Online Disassembler](https://web.archive.org/web/2023/https://onlinedisassembler.com/odaweb/)
- [Compiler Explorer](https://godbolt.org/)

### ARM Exploitation

- [Azeria Labs ARM Tutorials](https://azeria-labs.com/)
- [ARM Exploitation for IoT](https://www.exploit-db.com/docs/english/43906-arm-exploitation-for-iot.pdf)
- [Damn Vulnerable ARM Router (DVAR)](https://blog.exploitlab.net/2018/01/dvar-damn-vulnerable-arm-router.html)
- [Exploit Education](https://exploit.education/)
- [A Guide to ARM64 / AArch64 Assembly on Linux](https://web.archive.org/web/2024/https://modexp.wordpress.com/2018/10/30/arm64-assembly/)
- [ARMv8 AArch64/ARM64 Full Beginner's Assembly Tutorial](https://mariokartwii.com/armv8/)
- [A Noobs Guide to ARM Exploitation](https://ad2001.gitbook.io/a-noobs-guide-to-arm-exploitation/)
- [ARM64 Reversing And Exploitation Series (8ksec) - Parts 1-10](https://8ksec.io/arm64-reversing-and-exploitation-part-1-arm-instruction-set-simple-heap-overflow/)
- [AArch64 memory and paging](https://krinkinmu.github.io/2024/01/14/aarch64-virtual-memory.html)
- [We are ARMed no more ROPpery Here](https://zeyadazima.com/exploit%20development/pointer_pac/)

### Binary Analysis

- [Practical Binary Analysis](https://nostarch.com/binaryanalysis)

### Secure Boot

#### Development

- [Writing a Bootloader](https://3zanders.co.uk/2017/10/13/writing-a-bootloader/)

#### Bypasses

- [Pwn the ESP32 Secure Boot](https://web.archive.org/web/2024/https://limitedresults.com/2019/09/pwn-the-esp32-secure-boot/)
- [Pwn ESP32 Forever: Flash Encryption and Secure Boot Keys Extraction](https://web.archive.org/web/2024/https://limitedresults.com/2019/11/pwn-the-esp32-forever-flash-encryption-and-sec-boot-keys-extraction/)
- [ESP32 Secure Boot Bypass (CVE-2020-13629)](https://raelize.com/blog/espressif-esp32-bypassing-encrypted-secure-boot-cve-2020-13629/)
- [Amlogic S905 SoC: Bypassing Secure Boot](https://fredericb.info/2016/10/amlogic-s905-soc-bypassing-not-so.html)
- [Defeating Secure Boot with Symlink Attacks](https://www.anvilsecure.com/blog/defeating-secure-boot-with-symlink-attacks.html)
- [PS4 Secure Boot Hacking - Fail0verflow](https://www.psxhax.com/threads/ps4-aux-hax-5-psvr-secure-boot-hacking-with-keys-by-fail0verflow.12820/)
- [Dell BIOS Vulnerabilities - BIOSDisconnect](https://eclypsium.com/2021/06/24/biosdisconnect/)
- [U-Boot USB DFU Vulnerability (CVE-2022-2347)](https://research.nccgroup.com/2023/01/20/technical-advisory-u-boot-unchecked-download-size-and-direction-in-usb-dfu-cve-2022-2347/)
- [Breaking Secure Boot on Silicon Labs Gecko](https://blog.quarkslab.com/breaking-secure-boot-on-the-silicon-labs-gecko-platform.html)

### UEFI Security

- [Using Symbolic Execution to Detect UEFI Vulnerabilities](https://binarly.io/posts/Using_Symbolic_Execution_to_Detect_UEFI_Firmware_Vulnerabilities/index.html)
- [HP Enterprise UEFI Vulnerabilities](https://www.binarly.io/posts/Binarly_Finds_Six_High_Severity_Firmware_Vulnerabilities_in_HP_Enterprise_Devices/index.html)
- [Emulating and Exploiting UEFI Firmware](https://margin.re/2023/09/emulating-and-exploiting-uefi-firmware/)
- [The Dark Side of UEFI: A technical Deep-Dive into Cross-Silicon Exploitation](https://www.binarly.io/blog/the-dark-side-of-uefi-a-technical-deep-dive-into-cross-silicon-exploitation)
- [Inside the LogoFAIL PoC: From Integer Overflow to Arbitrary Code Execution](https://www.binarly.io/blog/inside-the-logofail-poc-from-integer-overflow-to-arbitrary-code-execution)
- [PixieFail: Nine vulnerabilities in Tianocore's EDK II IPv6 network stack](https://blog.quarkslab.com/pixiefail-nine-vulnerabilities-in-tianocores-edk-ii-ipv6-network-stack.html)
- [For Science! - Using an Unimpressive Bug in EDK II](https://blog.quarkslab.com/for-science-using-an-unimpressive-bug-in-edk-ii-to-do-some-fun-exploitation.html)
- [Hydroph0bia: SecureBoot bypass for Insyde H2O](https://coderush.me/hydroph0bia-part1/)
- [PKfail: Untrusted Platform Keys in UEFI Firmware (Binarly, 2024)](https://www.binarly.io/blog/pkfail-untrusted-platform-keys-undermine-secure-boot-on-uefi-ecosystem)
- [LogoFAIL: Image Parsing Vulnerabilities in System Firmware (Binarly)](https://www.binarly.io/blog/the-far-reaching-consequences-of-logofail)
- [BlackLotus UEFI Bootkit Analysis - ESET](https://www.welivesecurity.com/2023/03/01/blacklotus-uefi-bootkit-myth-confirmed/)
- [Bootkitty: First UEFI Bootkit for Linux (ESET, 2024)](https://www.welivesecurity.com/en/eset-research/bootkitty-analyzing-first-uefi-bootkit-linux/)
- [UEFI Firmware Rootkits: Myths and Reality (BlackHat 2024)](https://www.blackhat.com/us-24/briefings/schedule/index.html)
- [CVE-2024-0762 - PixieFail Followup TPM Bypass](https://eclypsium.com/blog/ueficanhazbufferoverflow-widespread-impact-from-vulnerability-in-popular-pc-and-server-firmware/)

### Symlink Attacks

- [Zip Slip Vulnerability](https://security.snyk.io/research/zip-slip-vulnerability)

---

### Router Firmware Analysis

- [A Journey into IoT: Discover Components and Ports](https://security.humanativaspa.it/a-journey-into-iot-unknown-chinese-alarm-part-1-discover-components-and-ports/)
- [A Journey into IoT: Firmware Dump and Analysis](https://security.humanativaspa.it/a-journey-into-iot-unknown-chinese-alarm-part-2-firmware-dump-and-analysis/)
- [A Journey into IoT: Radio Communications](https://security.humanativaspa.it/a-journey-into-iot-unknown-chinese-alarm-part-3-radio-communications/)
- [A Journey into IoT: Internal Communications](https://security.humanativaspa.it/a-journey-into-iot-unknown-chinese-alarm-part-4-internal-communications/)
- [Dynamic Analysis of Firmware Components in IoT Devices](https://ics-cert.kaspersky.com/publications/reports/2022/07/06/dynamic-analysis-of-firmware-components-in-iot-devices/)
- [RV130X Firmware Analysis](https://raffo24.github.io/hardware%20hacking/FirmwareAnalysis/)
- [TP-Link Firmware Decryption C210 V2 cloud camera bootloaders](https://watchfulip.github.io/28-12-24/tp-link_c210_v2.html)

### Router Exploitation

- [Hunting for Unauthenticated n-days in Asus Routers](https://www.shielder.com/blog/2024/01/hunting-for-~~un~~authenticated-n-days-in-asus-routers/)
- [Pulling MikroTik into the Limelight](https://margin.re/2022/06/pulling-mikrotik-into-the-limelight/)
- [Exploiting MikroTik RouterOS Hardware with CVE-2023-30799](https://vulncheck.com/blog/mikrotik-foisted-revisited)
- [Rooting Xiaomi WiFi Routers](https://blog.thalium.re/posts/rooting-xiaomi-wifi-routers/)
- [Route to Safety: Navigating Router Pitfalls](https://web.archive.org/web/2024/https://starlabs.sg/blog/2024/04-route-to-safety-navigating-router-pitfalls/)
- [ROPing our way to RCE](https://modzero.com/en/blog/roping-our-way-to-rce/)
- [ROPing Routers from scratch: Tenda Ac8v4](https://0reg.dev/blog/tenda-ac8-rop)
- [PwnAgent: A One-Click WAN-side RCE in Netgear RAX Routers](https://mahaloz.re/2023/02/25/pwnagent-netgear.html)
- [Puckungfu 2: Another NETGEAR WAN Command Injection](https://research.nccgroup.com/2024/02/09/puckungfu-2-another-netgear-wan-command-injection/)
- [Reversing, Discovering, And Exploiting A TP-Link Router Vulnerability - CVE-2024-54887](https://infosecwriteups.com/reversing-discovering-and-exploiting-a-tp-link-router-vulnerability-cve-2024-54887-341552c4b104)
- [Exploiting Zero-Day (CVE-2025-9961) Vulnerability in the TP-Link AX10 Router](https://blog.byteray.co.uk/exploiting-zero-day-cve-2025-9961-in-the-tp-link-ax10-router-8745f9af9c46)
- [FiberGateway GR241AG - Full Exploit Chain](https://r0ny.net/FiberGateway-GR241AG-Full-Exploit-Chain/)
- [Blackbox-Fuzzing of IoT Devices Using the Router TL-WR902AC](https://tsmr.eu/blackbox-fuzzing.html)
- [Rooting the TP-Link Tapo C200 Rev.5](https://quentinkaiser.be/security/2025/07/25/rooting-tapo-c200/)

#### Netgear Series

- [Netgear Orbi: Introduction, UART Access, Recon](https://blog.coffinsec.com/research/2022/06/12/orbi-hunting-0-intro-uart.html)
- [Netgear Orbi: Crashes in SOAP-API](https://blog.coffinsec.com/research/2022/06/19/orbi-hunting-1-soap-api-crashes.html)
- [Netgear Orbi: NDay Exploit CVE-2020-27861](https://blog.coffinsec.com/research/2022/07/02/orbi-nday-exploit-cve-2020-27861.html)
- [The Last Breath of Our Netgear RAX30 Bugs](https://starlabs.sg/blog/2022/12-the-last-breath-of-our-netgear-rax30-bugs-a-tragic-tale-before-pwn2own-toronto-2022/)

#### TP-Link Series

- [TP-Link TDDP Buffer Overflow Vulnerability](https://boschko.ca/tp-link-tddp-bof/)
- [Pwn2Own Tokyo 2020: Defeating the TP-Link AC1750](https://www.synacktiv.com/en/publications/pwn2own-tokyo-2020-defeating-the-tp-link-ac1750.html)
- [TP-Link Tapo c200 Camera Unauthenticated RCE (CVE-2021-4045)](https://www.hacefresko.com/posts/tp-link-tapo-c200-unauthenticated-rce)

#### Cisco Series

- [Patch Diffing a Cisco RV110W Firmware Update - Part 1](https://quentinkaiser.be/exploitdev/2020/09/23/ghetto-patch-diffing-cisco/)
- [CVE-2024-20356: Jailbreaking a Cisco appliance to run DOOM](https://labs.nettitude.com/blog/cve-2024-20356-jailbreaking-a-cisco-appliance-to-run-doom/)
- [Flashback Connects - Cisco RV340 SSL VPN RCE](https://www.flashback.sh/blog/flashback-connects-cisco-rv340-ssl-vpn-rce)

### Secure Boot Bypasses

- [Bypassing Secure Boot using Fault Injection](https://raelize.com/upload/research/2016/2016_BlackHat-EU_Bypassing-Secure-Boot-Using-Fault-Injection_NT-AS.pdf)
- [Breaking Secure Boot on Google Nest Hub (2nd Gen)](https://fredericb.info/2022/06/breaking-secure-boot-on-google-nest-hub-2nd-gen-to-run-ubuntu.html)
- [Booting into Breaches: Hunting Windows SecureBoot's Remote Attack Surfaces](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Yang-Booting-into-breaches-Wednesday.pdf)

## Network and Web Protocols

### MQTT

- [Introduction to MQTT](https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt)
- [MQTT Broker Security 101](https://payatu.com/blog/mqtt-broker-security/)
- [Hacking the IoT with MQTT](https://morphuslabs.com/hacking-the-iot-with-mqtt-8edaf0d07b9b)
- [IoT Security: RCE in MQTT Protocol](https://systemweakness.com/iot-security-rce-in-mqtt-protocol-929e533f12b4)
- [IoXY - MQTT Intercepting Proxy](https://blog.nviso.eu/2020/07/06/introducing-ioxy-an-open-source-mqtt-intercepting-proxy/)
- [MQTT-PWN](https://mqtt-pwn.readthedocs.io/en/latest/)

#### Fundamentals

- [Understanding the MQTT Protocol Packet Structure](https://www.steves-internet-guide.com/mqtt-protocol-messages-overview/)

#### Security and Exploitation

- [Are Smart Homes Vulnerable to Hacking?](https://blog.avast.com/mqtt-vulnerabilities-hacking-smart-homes)
- [Penetration Testing Sesame Smart Door Lock](https://www.diva-portal.org/smash/record.jsf?pid=diva2%3A1750933)
- [Servisnet Tessa - MQTT Credentials Dump (Metasploit)](https://www.exploit-db.com/exploits/50713)
- [Eclipse Mosquitto Unquoted Service Path](https://www.exploit-db.com/exploits/49673)
- [Burglars' IoT Paradise: MQTT on IoT Clouds (2020)](https://sites.google.com/view/attackdemos/)
- [The Fragility of Industrial IoT's Data Backbone (2018)](https://documents.trendmicro.com/assets/white_papers/wp-the-fragility-of-industrial-IoTs-data-backbone.pdf)
- [Exposed MQTT Brokers: Critical Implications (2016)](https://www.youtube.com/watch?v=8yQ6FFHUkfE)

#### Known CVEs

- [CVE-2020-13849](https://nvd.nist.gov/vuln/detail/CVE-2020-13849) - DoS vulnerability (CVSS 7.5)
- [CVE-2023-3028](https://nvd.nist.gov/vuln/detail/CVE-2023-3028) - Insufficient authentication (CVSS 9.8)
- [CVE-2021-0229](https://nvd.nist.gov/vuln/detail/CVE-2021-0229) - Resource consumption (CVSS 5.3)
- [CVE-2019-5432](https://nvd.nist.gov/vuln/detail/CVE-2019-5432) - Malformed packet crash (CVSS 7.5)

#### Tools

- [Mosquitto - Open Source MQTT Broker](https://mosquitto.org/)
- [HiveMQ](https://www.hivemq.com/)
- [MQTT Explorer](https://mqtt-explorer.com/)
- [MQTT Topic ACL Linter](https://github.com/visoar/mqtt-acl-linter) - Local-only static analysis for invalid, broad, duplicate, and overlapping MQTT topic-filter ACL rules; does not connect to a broker or replace a security audit.
- [Nmap MQTT Library](https://nmap.org/nsedoc/lib/mqtt.html)
- [Seven Best MQTT Client Tools](https://www.hivemq.com/blog/seven-best-mqtt-client-tools)

#### Applications

- [Using IoT MQTT for V2V and Connected Cars](https://mobilebit.wordpress.com/tag/mqtt/)
- [MQTT Hardware Development Projects](https://www.hackster.io/search?i=projects&q=Mqtt)
- [100,000 Connected Cars with Kubernetes, Kafka, MQTT, TensorFlow](https://dzone.com/articles/iot-live-demo-100000-connected-cars-with-kubernete)
- [Authenticating Devices Using MQTT with Auth0](https://auth0.com/docs/integrations/authenticate-devices-using-mqtt)
- [Deep Learning UDF for MQTT IoT Anomaly Detection](https://github.com/kaiwaehner/ksql-udf-deep-learning-mqtt-iot)
- [Guide to MQTT: Hacking a Doorbell](https://youtu.be/J_BAXVSVPVI)

#### Malware Research

- [WailingCrab Malware Using MQTT for C2](https://securityonline.info/wailingcrab-malware-evolves-embracing-mqtt-for-stealthier-c2-communication)
- [Alert: New WailingCrab Malware Loader](https://thehackernews.com/2023/11/alert-new-wailingcrab-malware-loader.html)
- [MQTT on Snapcraft](https://snapcraft.io/search?q=mqtt)

### CoAP

- [IETF Security Protocol Comparison](https://datatracker.ietf.org/doc/draft-ietf-iotops-security-protocol-comparison/03/)
- [RFC 8613 - OSCORE](https://datatracker.ietf.org/doc/html/rfc8613)
- [Radware - CoAP Protocol Overview](https://www.radware.com/security/ddos-knowledge-center/ddospedia/coap/)

#### Specifications and Security

- [EMQX on CoAP and IoT Security (2024)](https://www.emqx.com/en/blog/iot-protocols-mqtt-coap-lwm2m)
- [RFC 8323 - CoAP over TCP](https://datatracker.ietf.org/doc/html/rfc8323)
- [RFC 8824 - SCHC Header Compression](https://datatracker.ietf.org/doc/html/rfc8824)

#### Tools - Software

- [CoAP NSE (Nmap)](https://nmap.org/nsedoc/lib/coap.html)
- [Copper4Cr - CoAP User-Agent for Chrome](https://github.com/mkovatsc/Copper4Cr)
- [libcoap CLI Tools](https://github.com/obgm/libcoap)
- [Scapy CoAP Plugin](https://github.com/secdev/scapy)
- [Eclipse Californium (Java)](https://www.eclipse.org/californium/)
- [Peach Fuzzer](https://peachtech.gitlab.io/peach-fuzzer-community/)

#### Tools - Hardware

- [Raspberry Pi / Arduino + 6LoWPAN](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RPL-border-router)
- [Zolertia](https://zolertia.io/)
- [OpenMote](https://web.archive.org/web/2022/http://www.openmote.com/)
- [Nordic Boards](https://www.nordicsemi.com/)

#### Research and Tutorials

- [SpectralOps - Top IoT Protocol Security Issues](https://spectralops.io/blog/top-5-most-commonly-used-iot-protocols-and-their-security-issues/)
- [CoAP Exposure Study (2024)](https://raid2024.github.io/papers/raid2024-9.pdf)
- [CoAP Amplification Attack (2019)](https://www.netscout.com/blog/asert/coap-attacks-wild)

### mTLS

#### Tools

| Tool                      | Use                                                                                             | Link                                                                                                     |
| ------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| mtls-intercept            | Reverse proxy that dynamically signs client certs to MITM full mTLS sessions                    | [github.com/fungaren/mtls-intercept](https://github.com/fungaren/mtls-intercept)                         |
| mitmproxy                 | Configure client_certs with extracted IoT device cert to impersonate device in mTLS handshake   | [mitmproxy.org](https://mitmproxy.org)                                                                   |
| SSLsplit                  | Transparent mTLS proxy - forward extracted device cert to complete mutual handshake with cloud  | [github.com/droe/sslsplit](https://github.com/droe/sslsplit)                                             |
| eCapture (eBPF)           | Hook OpenSSL/BoringSSL on Linux IoT gateways pre-encrypt - decrypts mTLS + TLS 1.3 + PFS        | [ecapture.cc](https://ecapture.cc)                                                                       |
| Wireshark + SSLKEYLOGFILE | Decrypt captured mTLS sessions from IoT gateways using NSS pre-master secret logs               | [wiki.wireshark.org/TLS](https://wiki.wireshark.org/TLS)                                                 |
| Frida                     | Runtime hook SSLContext, TrustManager, KeyManager in Android IoT companion apps                 | [frida.re](https://frida.re/)                                                                            |
| Objection                 | Android sslpinning disable - strips mTLS pinning in companion apps                              | [github.com/sensepost/objection](https://github.com/sensepost/objection)                                 |
| apk-mitm                  | Statically patches IoT companion APK to disable mTLS cert pinning                               | [github.com/shroudedcode/apk-mitm](https://github.com/shroudedcode/apk-mitm)                             |
| MagiskTrustUserCerts      | Moves custom CA to system store on rooted Android POS/kiosk to complete mTLS MITM               | [github.com/NVISOsecurity/MagiskTrustUserCerts](https://github.com/NVISOsecurity/MagiskTrustUserCerts)   |
| frida-multiple-unpinning  | Universal Frida script targeting 20+ mTLS/pinning patterns in hardened IoT apps                 | [github.com/httptoolkit/frida-android-unpinning](https://github.com/httptoolkit/frida-android-unpinning) |
| NEU-SNS/IoTLS             | IMC'21 research repo - SSLKEYLOGFILE files to decrypt MITM'd mTLS connections across 32 devices | [github.com/NEU-SNS/IoTLS](https://github.com/NEU-SNS/IoTLS)                                             |
| mitmrouter                | Linux-based IoT traffic interception router - intercepts device TLS at network level            | [github.com/nmatt0/mitmrouter](https://github.com/nmatt0/mitmrouter)                                     |

#### Blogs & Articles

- [mTLS: When Certificate Authentication is Done Wrong](https://github.blog/security/vulnerability-research/mtls-when-certificate-authentication-is-done-wrong/)
- [mTLS Authentication in IoT: Enhancing Security for Connected Devices](https://www.regamiota.com/post/mtls-authentication-in-iot-enhancing-security-for-connected-devices)
- [Hands On IoT MitM Part 1 - AWS IoT MQTT + mTLS Interception](https://samrambles.com/projects/hunter-hacking/hands-on-iot-mitm-part-1/)
- [OWASP MASTG-TECH-0012: Bypassing Certificate Pinning in Android IoT Companion Apps](https://mas.owasp.org/MASTG/techniques/android/MASTG-TECH-0012/)
- [Theory to Practice: mTLS in Action Part 1](https://klika-tech.com/blog/2025/08/28/theory-to-practice-mtls-in-action-part-1)
- [Configuring mTLS on Mosquitto MQTT Broker](https://mosquitto.org/man/mosquitto-tls-7.html)
- [AWS IoT Docs: X.509 Client Certificates and Fleet Provisioning](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html)
- [Azure IoT Hub: mTLS X.509 CA Authentication Concept](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-x509ca-concept)

#### Research Papers

- [Evaluation of TLS and mTLS in Internet of Things Systems - MIUN DiVA, 2024](https://miun.diva-portal.org/smash/record.jsf?pid=diva2%3A1937634)
- [Atlas: Enabling Cross-Vendor mTLS Authentication for IoT - arXiv 2025](https://arxiv.org/html/2602.09263v1)
- [Lightweight mTLS Authentication for Industrial IoT - PMC/NIH 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10222187/)
- [Quantum-Enhanced mTLS for IoT Battlefield Networks - IJPSAT](https://ijpsat.org/index.php/ijpsat/article/download/6969/4447)
- [AI vs. IoT Security: Fingerprinting and Defenses Against TLS Attacks - IEEE Xplore 2025](https://ieeexplore.ieee.org/document/11168239/)

#### YouTube

- [Intercepting IoT Device Traffic with ARP Poisoning + mitmproxy TLS Intercept](https://www.youtube.com/watch?v=f7XFcZ2_9ww)
- [Using Linux to Intercept IoT Device Traffic with mitmrouter](https://www.youtube.com/watch?v=k134j9E5oZE)
- [Mutual TLS - The Backend Engineering Show Deep Dive](https://www.youtube.com/watch?v=KwpV-ICpkc4)
- [Intercepting SSL/TLS - Fiddler and MITMProxy Decrypt Walkthrough](https://www.youtube.com/watch?v=gJiVbhyBixM)
- [Decrypting Kubernetes mTLS Traffic - eCapture, Custom CA, eBPF Methods](https://www.youtube.com/watch?v=4gNuZFkpz8U)
- [Mastering mTLS: Stop MITM Attacks and Boost API/IoT Security](https://www.youtube.com/watch?v=F-H5ftwKarc)
- [Introduction to IoT Penetration Testing Webinar - CyberWarFare Labs](https://www.youtube.com/watch?v=qMdg-Rj53jA)

### IoT Protocols Overview

- [IoT Protocols Overview](https://www.postscapes.com/internet-of-things-protocols/)
- [IoT Architecture](https://www.c-sharpcorner.com/UploadFile/f88748/internet-of-things-part-2/)
- [Attacking IoT Devices from Web Perspective](https://lug.uniroma2.it/eventi/linux-day-23/files/Linux%20Day%20-%20Attacking%20IoT%20Devices.pdf)
- [Awesome Industrial Protocols](https://github.com/Orange-Cyberdefense/awesome-industrial-protocols)

### UPnP and Service Discovery

- [CallStranger: UPnP SUBSCRIBE Abuse (2020)](https://www.kb.cert.org/vuls/id/339275)
- [Apple Wireless Direct Link Attacks (2019)](https://www.usenix.org/conference/usenixsecurity19/presentation/stute)
- [mDNS Responding to Queries from Outside the Local Link (2015)](https://kb.cert.org/vuls/id/550620)
- [Security Flaws in Universal Plug and Play (2013)](https://www.rapid7.com/blog/post/2013/01/29/security-flaws-in-universal-plug-and-play-unplug-dont-play/)

### Embedded TCP/IP Stack Vulnerabilities

- [INFRA:HALT: NicheStack Vulnerabilities (2021)](https://jfrog.com/wp-content/uploads/2021/08/INFRA-HALT_Nichestack-Report_FINAL.pdf)
- [NAME:WRECK: DNS Flaws in TCP/IP Stacks (2021)](https://www.forescout.com/research-labs/namewreck/)
- [AMNESIA:33: Open Source TCP/IP Stacks (2020)](https://i.blackhat.com/eu-20/Wednesday/eu-20-dosSantos-How-Embedded-TCPIP-Stacks-Breed-Critical-Vulnerabilities-wp.pdf)
- [Ripple20: Treck TCP/IP Stack (2020)](https://www.kb.cert.org/vuls/id/257161)
- [URGENT/11: VxWorks TCP/IP Stack Flaws (2019)](https://www.windriver.com/security/announcements/tcp-ip-network-stack-ipnet-urgent11)

### DNS and TLS

- [uClibc DNS Poisoning (2022)](https://www.nozominetworks.com/blog/nozomi-networks-discovers-unpatched-dns-bug-in-popular-c-standard-library-putting-iot-at-risk)
- [DNSpooq: dnsmasq Cache Poisoning and Memory Corruption (2021)](https://www.kb.cert.org/vuls/id/434904)
- [SAD DNS: Side-Channel DNS Cache Poisoning (2020)](https://www.saddns.net/)
- [House of Keys: Shared Keys in Embedded Firmware (2015)](https://sec-consult.com/blog/detail/house-of-keys-industry-wide-https/)
- [Heartbleed (2014)](https://heartbleed.com/)
- [Mining Your Ps and Qs: Weak Keys in Network Devices (2012)](https://factorable.net/)

## Cloud and Backend Security

### AWS IoT Security

- [AWS Penetration Testing Policy](https://aws.amazon.com/security/penetration-testing/)
- [AWS Pentesting Guide - HackerOne](https://www.hackerone.com/knowledge-center/penetration-testing-aws-practical-guide)
- [A few notes on AWS Nitro Enclaves](https://blog.trailofbits.com/2024/02/16/a-few-notes-on-aws-nitro-enclaves-images-and-attestation/)

#### Fundamentals

- [Comprehensive AWS Pentesting Guide - BreachLock](https://www.breachlock.com/resources/blog/comprehensive-aws-pentesting-guide/)
- [AWS Pentest Methodology - MorattiSec](https://medium.com/@MorattiSec/my-aws-pentest-methodology-14c333b7fb58)
- [AWS Penetration Testing Methodology - Rootshell](https://www.rootshellsecurity.net/aws-penetration-testing-methodology-and-guidelines/)
- [AWS Penetration Testing Techniques 2025](https://deepstrike.io/blog/aws-penetration-testing-guide-techniques-and-methodology)

#### Tools

- [CloudFox - Cloud Attack Paths](https://github.com/BishopFox/cloudfox)
- [S3Scanner - Leaky Bucket Discovery](https://github.com/sa7mon/S3Scanner)
- [Cloudfoxable Labs](https://github.com/BishopFox/cloudfoxable)
- [AWS Security Pentesting Resources](https://github.com/redskycyber/Cloud-Security/blob/main/AWS-Security-Pentesting-Resources.md)
- [Pacu - AWS Exploitation Framework](https://github.com/RhinoSecurityLabs/pacu)
- [ScoutSuite - Multi-cloud Security Auditing](https://github.com/nccgroup/ScoutSuite)
- [Prowler - Cloud Security Assessment](https://github.com/prowler-cloud/prowler)

#### Vulnerabilities

- [7 Best AWS Pentesting Tools 2026](https://www.getastra.com/blog/cloud/aws/aws-pentesting-tools/)
- [PayloadsAllTheThings - AWS Pentest](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Methodology%20and%20Resources/Cloud%20-%20AWS%20Pentest.md)

### Firebase / Cloud Misconfigurations

- [Firebase Security Rules Testing](https://firebase.google.com/docs/rules/unit-tests)
- [Misconfigured Firebase Databases](https://web.archive.org/web/2022/https://www.comparitech.com/blog/information-security/firebase-misconfiguration-vulnerability/)

---

## Mobile Application Security

### Android

- [Android App Reverse Engineering 101](https://maddiestone.github.io/AndroidAppRE/)
- [Android Application Pentesting Book](https://www.packtpub.com/hardware-and-creative/learning-pentesting-android-devices)
- [Android Pentest Video Course - TutorialsPoint](https://www.youtube.com/watch?v=zHknRia3I6s&list=PLWPirh4EWFpESLreb04c4eZoCvJQJrC6H)
- [Android Tamer](https://github.com/AndroidTamer/Tools_Repository)
- [Android Hacker's Handbook](https://www.amazon.in/Android-Hackers-Handbook-MISL-WILEY-Joshua/dp/812654922X)
- [A first look at Android 14 forensics](https://blog.digital-forensics.it/2024/01/a-first-look-at-android-14-forensics.html?m=1)
- [Deobfuscating Android ARM64 strings with Ghidra](https://blog.nviso.eu/2024/01/15/deobfuscating-android-arm64-strings-with-ghidra-emulating-patching-and-automating/)
- [Introduction to Fuzzing Android Native Components](https://blog.convisoappsec.com/en/introduction-to-fuzzing-android-native-components/)
- [Hacking Android Games](https://8ksec.io/hacking-android-games/)
- [Intercepting HTTPS Communication in Flutter](https://sensepost.com/blog/2025/intercepting-https-communication-in-flutter-going-full-hardcore-mode-with-frida/)

#### Android Kernel Exploitation

- [Android Kernel Exploitation](https://cloudfuzz.github.io/android-kernel-exploitation/)
- [Attacking Android Binder: Analysis and Exploitation of CVE-2023-20938](https://androidoffsec.withgoogle.com/posts/attacking-android-binder-analysis-and-exploitation-of-cve-2023-20938/)
- [Attacking the Android kernel using the Qualcomm TrustZone](https://tamirzb.com/attacking-android-kernel-using-qualcomm-trustzone)
- [Driving forward in Android drivers](https://googleprojectzero.blogspot.com/2024/06/driving-forward-in-android-drivers.html)
- [Analyzing a Modern In-the-wild Android Exploit](https://googleprojectzero.blogspot.com/2023/09/analyzing-modern-in-wild-android-exploit.html)
- [Exploiting Android's Hardened Memory Allocator](https://www.usenix.org/system/files/woot24-mao.pdf)
- [GPUAF - Two ways of Rooting All Qualcomm based Android phones](https://powerofcommunity.net/)
- [The Qualcomm DSP Driver - Unexpectedly Excavating an Exploit](https://googleprojectzero.blogspot.com/2024/12/qualcomm-dsp-driver-unexpectedly-excavating-exploit.html)
- [Qualcomm DSP Kernel Internals](https://streypaws.github.io/posts/DSP-Kernel-Internals/)
- [Binder Fuzzing](https://androidoffsec.withgoogle.com/posts/binder-fuzzing/)

#### Android Scudo Allocator

- [Android: Scudo](https://technologeeks.com/blog/Scudo/)
- [Behind the Shield: Unmasking Scudo's Defenses](https://www.synacktiv.com/en/publications/behind-the-shield-unmasking-scudos-defenses)
- [scudo Hardened Allocator - Unofficial Internals Documentation](https://www.l3harris.com/newsroom/editorial/2023/10/scudo-hardened-allocator-unofficial-internals-documentation)

### iOS

- [iOS Pentesting Guide](https://web.securityinnovation.com/hubfs/iOS%20Hacking%20Guide.pdf)
- [OWASP Mobile Security Testing Guide](https://owasp.org/www-project-mobile-security-testing-guide/)
- [An iOS hacker tries Android](https://googleprojectzero.blogspot.com/2020/12/an-ios-hacker-tries-android.html)
- [Analyzing iOS Kernel Panic Logs](https://8ksec.io/analyzing-kernel-panic-ios/)
- [Blasting Past iOS 18](https://blog.dfsec.com/ios/2025/05/30/blasting-past-ios-18/)
- [Emulating an iPhone in QEMU](https://eshard.com/posts/emulating-ios-14-with-qemu)
- [First analysis of Apple's USB Restricted Mode bypass (CVE-2025-24200)](https://blog.quarkslab.com/first-analysis-of-apples-usb-restricted-mode-bypass-cve-2025-24200.html)
- [Exploring UNIX pipes for iOS kernel exploit primitives](https://www.corellium.com/blog/exploring-unix-pipes-for-ios-kernel-exploit-primitives)

## Industrial and Automotive

### ICS/SCADA

- [ICS Village](https://www.icsvillage.com/)
- [ICS Discord Group](https://discord.com/invite/CmDDsFK)
- [Controlthings.io Platform](https://www.controlthings.io/platform)
- [Applied Cyber Security and the Smart Grid](https://www.amazon.com/Applied-Cyber-Security-Smart-Grid/dp/1597499986/)
- [Deep Lateral Movement in OT Networks](https://www.forescout.com/resources/l1-lateral-movement-reportg)
- [Hacking ICS Historians: The Pivot Point from IT to OT](https://claroty.com/team82/research/hacking-ics-historians-the-pivot-point-from-it-to-ot)
- [OPC UA Deep Dive Series - Parts 1-5](https://claroty.com/team82/research/opc-ua-deep-dive-history-of-the-opc-ua-protocol)
- [Inside a New OT/IoT Cyberweapon: IOCONTROL](https://claroty.com/team82/research/inside-a-new-ot-iot-cyber-weapon-iocontrol)
- [Attention, High Voltage: Exploring the Attack Surface of the Rockwell Automation PowerMonitor 1000](https://claroty.com/team82/research/attention-high-voltage-exploring-the-attack-surface-of-the-rockwell-automation-powermonitor-1000)
- [OPC UA Cryptographic Authentication Bypass (2025)](https://www.youtube.com/watch?v=dFYR2oOK8wg)
- [FrostyGoop: Modbus-Based ICS Malware (2024)](https://www.dragos.com/blog/protect-against-frostygoop-ics-malware-targeting-operational-technology)
- [PIPEDREAM / INCONTROLLER ICS Toolkit (2022)](https://www.youtube.com/watch?v=_dz6VNYSSJ0)
- [Rogue7: Rogue Engineering Station Attacks on S7 (2019)](https://i.blackhat.com/USA-19/Thursday/us-19-Bitan-Rogue7-Rogue-Engineering-Station-Attacks-On-S7-Simatic-PLCs-wp.pdf)
- [Industroyer: Grid Protocol Malware (2017)](https://www.welivesecurity.com/2017/06/12/industroyer-biggest-threat-industrial-control-systems-since-stuxnet/)
- [Modbus Unauthenticated Command Injection (2017)](https://www.youtube.com/watch?v=A_B69Rifu1g)
- [TRITON: Safety Instrumented System Attack (2017)](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton)
- [Project Robus: DNP3 Implementation Flaws (2014)](https://dale-peterson.com/2014/01/23/s4x14-video-crain-sistrunk-project-robus-master-serial-killer/)
- [Project Basecamp: Insecure by Design PLCs (2012)](https://github.com/digitalbond/Basecamp)
- [Exploiting Siemens Simatic S7 PLCs (2011)](https://media.blackhat.com/bh-us-11/Beresford/BH_US11_Beresford_S7_PLCs_WP.pdf)

### Automotive Security

- [Awesome Vehicle Security](https://github.com/jaredthecoder/awesome-vehicle-security)
- [Car Hacking Village](https://www.carhackingvillage.com/)
- [Jeep Hack](https://illmatics.com/Remote%20Car%20Hacking.pdf)
- [Subaru Head Unit Jailbreak](https://github.com/sgayou/subaru-starlink-research/blob/master/doc/README.md)
- [Car Hacking Practical Guide 101](https://medium.com/@yogeshojha/car-hacking-101-practical-guide-to-exploiting-can-bus-using-instrument-cluster-simulator-part-i-cd88d3eb4a53)
- [CAN Injection: keyless car theft](https://kentindell.github.io/2023/04/03/can-injection/)
- [How I Hacked my Car Series - Parts 1-6](https://programmingwithstyle.com/posts/howihackedmycar/)
- [How I Also Hacked my Car](https://goncalomb.com/blog/2024/01/30/f57cf19b-how-i-also-hacked-my-car)
- [Extracting Secure Onboard Communication (SecOC) keys from a 2021 Toyota RAV4 Prime](https://icanhack.nl/blog/secoc-key-extraction/)
- [Recovering an ECU firmware using disassembler and branches](https://blog.quarkslab.com/recovering-an-ecu-firmware-using-disassembler-and-branches.html)
- [Automotive Memory Protection Units: Uncovering Hidden Vulnerabilities](https://plaxidityx.com/blog/blog-post/is-your-memory-protecteduncovering-hidden-vulnerabilities-in-automotive-mpu-mechanisms/)
- [Web Hackers vs The Auto Industry: Critical Vulnerabilities in Cars (Sam Curry, 2023)](https://samcurry.net/web-hackers-vs-the-auto-industry/)
- [Hacking Kia: Remotely Controlling Cars With Just a License Plate (Sam Curry, 2024)](https://samcurry.net/hacking-kia)
- [Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel (Sam Curry, 2025)](https://samcurry.net/hacking-subaru)
- [Pwn2Own Automotive (ZDI Blog Category - 2024 & 2025 Tokyo)](https://www.zerodayinitiative.com/blog/category/Pwn2Own)
- [Synacktiv Publications - Pwn2Own Automotive Writeups](https://www.synacktiv.com/publications)
- [Awesome CAN Bus - Curated Resources](https://github.com/iDoka/awesome-canbus)
- [CAN Error Handling: Scan-Then-Strike Attack (2021)](https://www.usenix.org/conference/usenixsecurity21/presentation/serag)
- [Free-Fall: Tesla Model S from Wireless to CAN Bus (2017)](https://www.blackhat.com/docs/us-17/thursday/us-17-Nie-Free-Fall-Hacking-Tesla-From-Wireless-To-CAN-Bus-wp.pdf)
- [CAN Bus-Off Attack (2016)](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf)
- [Adventures in Automotive Networks and Control Units (2013)](https://illmatics.com/car_hacking.pdf)
- [Comprehensive Experimental Analyses of Automotive Attack Surfaces (2011)](https://www.autosec.org/pubs/cars-usenixsec2011.pdf)
- [Experimental Security Analysis of a Modern Automobile (2010)](https://www.autosec.org/pubs/cars-oakland2010.pdf)
- [RollBack: Time-Agnostic Replay Attack on RKE Systems (2022)](https://arxiv.org/abs/2210.11923)
- [Rolling-PWN: Honda Rolling Code Desync Attack (2022)](https://rollingpwn.github.io/rolling-pwn/)
- [Tesla Model X Keyless Entry Attack (2020)](https://www.imec-int.com/en/press/belgian-security-researchers-ku-leuven-and-imec-demonstrate-serious-flaws-tesla-model-x)
- [Fast, Furious and Insecure: Tesla Model S Keyless Entry (2018)](https://www.esat.kuleuven.be/cosic/news/fast-furious-and-insecure-passive-keyless-entry-and-start-in-modern-supercars/)
- [MouseJack (2016)](https://www.bastille.net/research/vulnerabilities/mousejack/technical-details)
- [Dismantling Megamos Crypto (2015)](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/verdult)
- [RollJam: Drive It Like You Hacked It (2015)](https://samy.pl/defcon2015/)
- [Relay Attacks on Passive Keyless Entry and Start Systems (2011)](https://eprint.iacr.org/2010/332)
- [Physical Cryptanalysis of KeeLoq Code Hopping Applications (2008)](https://eprint.iacr.org/2008/058)
- [Back in the Driver's Seat: Recovering Critical Data from Tesla Autopilot Using Voltage Glitching (2023)](https://media.ccc.de/v/37c3-12144-back_in_the_driver_s_seat_recovering_critical_data_from_tesla_autopilot_using_voltage_glitching)

### EV Chargers

- [A Detailed Look at Pwn2own Automotive EV Charger Hardware](https://www.zerodayinitiative.com/blog/2023/11/28/a-detailed-look-at-pwn2own-automotive-ev-charger-hardware)
- [Pwn2Own Automotive 2024: Hacking the ChargePoint Home Flex](https://sector7.computest.nl/post/2024-08-pwn2own-automotive-chargepoint-home-flex/)
- [Reverse engineering an EV charger](https://www.mnemonic.io/no/resources/blog/reverse-engineering-an-ev-charger/)
- [Pwn2Own Automotive 2024: Autel MaxiCharger Analysis (Computest Sector7)](https://sector7.computest.nl/post/2024-04-pwn2own-automotive-autel-maxicharger/)
- [SaiFlow Blog - OCPP/EV Charging Protocol Vulnerabilities](https://www.saiflow.com/blog/)
- [HotWire: EV Impersonation and Forced Discharge (2026)](https://www.usenix.org/conference/woot26/presentation/chen)
- [ISO 15118 Plug and Charge Relay Attack (2026)](https://www.youtube.com/watch?v=8ogVJCsyyt4)
- [OCPP Charger Connection Hijacking (2023)](https://thehackernews.com/2023/02/is-your-ev-charging-station-safe-new.html)
- [Brokenwire: Wireless Disruption of CCS Charging (2022)](https://www.brokenwire.fail/)
- [Losing the Car Keys: PHY-Layer Insecurity in EV Charging (2019)](https://www.usenix.org/conference/usenixsecurity19/presentation/baker)
- [V2G Injector: Attacking Charging over Power-Line (2019)](https://github.com/FlUxIuS/V2GInjector)

---

## Critical Vulnerabilities and Zero-Days

### Medical Devices

- [Eppendorf BioFlo 320 Bioreactor Hard-Coded VNC Password (2026)](https://nvd.nist.gov/vuln/detail/CVE-2026-7251)
- [OFFIS DCMTK DICOM Toolkit Path Traversal (2026)](https://nvd.nist.gov/vuln/detail/CVE-2026-50003)
- [Contec CMS8000 Patient Monitor Backdoor and RCE (2025)](https://cisa.gov/news-events/ics-medical-advisories/icsma-25-030-01)
- [MedDream PACS Server DICOM Parsing RCE (2025)](https://www.zerodayinitiative.com/advisories/ZDI-25-243/)
- [Baxter Connex Health Portal SQL Injection (2024)](https://cisa.gov/news-events/ics-medical-advisories/icsma-24-249-01)
- [Baxter Life2000 Ventilator Flaws (2024)](https://cisa.gov/news-events/ics-medical-advisories/icsma-24-319-01)
- [Illumina Universal Copy Service: DNA Sequencer RCE (2023)](https://cisa.gov/news-events/ics-medical-advisories/icsma-23-117-01)
- [Access:7: PTC Axeda Remote Agent Flaws (2022)](https://www.forescout.com/blog/access-7-vulnerabilities-impact-supply-chain-component-in-medical-and-iot-device-models)
- [JekyllBot:5: Aethon TUG Hospital Robot Takeover (2022)](https://us-cert.cisa.gov/ics/advisories/icsa-22-102-05)
- [B. Braun Infusomat Infusion Pump Dose Tampering (2021)](https://us-cert.cisa.gov/ics/advisories/icsma-21-294-01)
- [NUCLEUS:13: Nucleus TCP/IP Stack Flaws (2021)](https://www.forescout.com/research-labs/nucleus-13/)
- [PwnedPiper: Swisslog Translogic Pneumatic Tube System (2021)](https://www.armis.com/PwnedPiper)
- [MDhex: GE CARESCAPE Patient Monitoring Flaws (2020)](https://us-cert.cisa.gov/ics/advisories/icsma-20-023-01)
- [BD Alaris Gateway Workstation Unauthorized Firmware (2019)](https://www.cisa.gov/ics/advisories/ICSMA-19-164-01)
- [Medtronic Conexus Cardiac Implant Telemetry Flaw (2019)](https://cisa.gov/ics/advisories/ICSMA-19-080-01)
- [Natus NeuroWorks EEG Software RCE (2018)](https://blog.talosintelligence.com/vulnerability-spotlight-natus/)

### Vehicles

- [BLE Theft Auto: KARR Aftermarket Car Security Systems (2026)](https://bleauto.sysnet.ucsd.edu/)
- [Two Automaker Connected-Vehicle Backends Takeover (2026)](https://www.tomshardware.com/tech-industry/cyber-security/all-net-connected-vehicles-from-two-major-automakers-allowed-hackers-to-remotely-unlock-doors-and-start-the-engine-now-patched-hard-coded-credentials-and-bypassed-mfa-security-showcase-a-lack-of-101-level-best-practices)
- [Nissan Leaf Remote Compromise to Steering Control (2025)](https://www.securityweek.com/nissan-leaf-hacked-for-remote-spying-physical-takeover/amp/)
- [Tesla Model 3 Zero-Click RCE via TPMS (2025)](https://www.zerodayinitiative.com/advisories/ZDI-25-265)
- [Truck-to-Truck Worm via Commercial ELDs (2024)](https://www.ndss-symposium.org/wp-content/uploads/vehiclesec2024-47-paper.pdf)
- [Syrus4 Fleet IoT Gateway Unsecured MQTT RCE (2023)](https://nvd.nist.gov/vuln/detail/CVE-2023-6248)
- [MiCODUS MV720 GPS Tracker Flaws (2022)](https://www.cisa.gov/ics/advisories/icsa-22-200-01)
- [PLC4TRUCKS: Trailer Brake Controller RF Exposure (2022)](https://www.cisa.gov/uscert/ics/advisories/icsa-22-063-01)
- [TBONE: Zero-Click Tesla Infotainment Exploit via Drone (2021)](https://securityweek.com/tesla-car-hacked-remotely-drone-zero-click-exploit)
- [Smart Car Alarm API Flaws: Viper and Pandora (2019)](https://www.pentestpartners.com/security-blog/gone-in-six-seconds-exploiting-car-alarms/)
- [Tesla Autopilot Remote Root and Steering Control (2019)](https://keenlab.tencent.com/en/2019/03/29/Tencent-Keen-Security-Lab-Experimental-Security-Research-of-Tesla-Autopilot/)
- [BMW Connected Car Remote Exploitation (2018)](https://keenlab.tencent.com/en/2018/05/22/New-CarHacking-Research-by-KeenLab-Experimental-Security-Assessment-of-BMW-Cars/)

### Mobile Zero-Click

- [0-Click Exploit Chains for Pixel 9 and Pixel 10 (2026)](https://projectzero.google/2026/01/pixel-0-click-part-1.html)
- [Android Wireless ADB Authentication Bypass (2026)](https://source.android.com/docs/security/bulletin/2026/2026-05-01)
- [Pegasus iMessage Zero-Click Against Serbian Activist (2026)](https://citizenlab.ca/research/pegasus-spyware-infection-of-serbian-activist/)
- [Pixel Cellular Modem Zero-Day (2026)](https://securityaffairs.com/199193/security/google-patches-pixel-modem-zero-day-exploited-in-targeted-attacks.html)
- [WeWorm: Zero-Click Worm over WeChat Calls (2026)](https://calif.io/research/weworm)
- [AirBorne: AirPlay and CarPlay Zero-Click RCE (2025)](https://www.oligo.security/blog/airborne)
- [Graphite Caught: Paragon iMessage Zero-Click (2025)](https://citizenlab.ca/research/first-forensic-confirmation-of-paragons-ios-mercenary-spyware-finds-journalists-targeted/)
- [WhatsApp and ImageIO Zero-Click Chain (2025)](https://techcrunch.com/2025/08/29/whatsapp-fixes-zero-click-bug-used-to-hack-apple-users-with-spyware/)
- [BLASTPASS: PassKit Image Zero-Click (2023)](https://citizenlab.ca/2023/09/blastpass-nso-group-iphone-zero-click-zero-day-exploit-captured-in-the-wild/)
- [Internet-to-Baseband RCE in Exynos Modems (2023)](https://projectzero.google/2023/03/multiple-internet-to-baseband-remote-rce.html)
- [Triple Threat: PWNYOURHOME and FINDMYPWN (2023)](https://citizenlab.ca/2023/04/nso-groups-pegasus-spyware-returns-in-2022/)
- [FORCEDENTRY: NSO iMessage Zero-Click (2021)](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html)
- [The State of State Machines: Calls That Connect Unanswered (2021)](https://projectzero.google/2021/01/the-state-of-state-machines.html)
- [BlueFrag: Android Bluetooth Zero-Click RCE (2020)](https://insinuator.net/2020/04/cve-2020-0022-an-android-8-0-9-0-bluetooth-zero-click-rce-bluefrag/)
- [iOS Zero-Click Radio Proximity Exploit over AWDL (2020)](https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html)
- [Samsung Qmage MMS Zero-Click (2020)](https://projectzero.google/2020/07/mms-exploit-part-1-introduction-to-qmage.html)
- [The Great iPwn: KISMET iMessage Zero-Click (2020)](https://citizenlab.ca/2020/12/the-great-ipwn-journalists-hacked-with-suspected-nso-group-imessage-zero-click-exploit/)
- [Remote Interactionless iMessage Vulnerabilities (2019)](https://projectzero.google/2020/01/remote-iphone-exploitation-part-1.html)
- [WhatsApp VoIP Call Zero-Click (NSO) (2019)](https://research.checkpoint.com/2019/the-nso-whatsapp-vulnerability-this-is-how-it-happened/)
- [Stagefright: Android Media Framework RCE via MMS (2015)](https://blackhat.com/docs/us-15/materials/us-15-Drake-Stagefright-Scary-Code-In-The-Heart-Of-Android.pdf)

### Routers and Edge Devices

- [Cisco ASA/FTD VPN Web Server Pre-Auth RCE (2026)](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV)
- [Citrix NetScaler Pre-Auth Command Injection (2026)](https://labs.watchtowr.com/oh-look-the-foot-gun-went-off-again-citrix-netscaler-preauth-command-injection-cve-2026-88771/)
- [SonicWall SMA1000 Pre-Auth Deserialization (2025)](https://www.sonicwall.com/support/notices/product-notice-urgent-security-notification-sma-1000/kA1VN0000000RD70AM)
- [WatchGuard Firebox IKEv2 Out-of-Bounds Write (2025)](https://labs.watchtowr.com/yikes-watchguard-fireware-os-ikev2-out-of-bounds-write-cve-2025-9242/)
- [FortiOS SSL VPN Out-of-Bounds Write (2024)](https://tenable.com/blog/cve-2024-21762-critical-fortinet-fortios-out-of-bound-write-ssl-vpn-vulnerability)
- [Ivanti Connect Secure Zero-Day Chain (2024)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-060b)
- [PAN-OS GlobalProtect Zero-Day Command Injection (2024)](https://security.paloaltonetworks.com/CVE-2024-3400)
- [Cisco IOS XE Web UI Zero-Day (2023)](https://www.cisco.com/c/en/us/support/docs/csa/cisco-sa-iosxe-webui-privesc-j22SaA4z.html)
- [Zyxel Firewall IKE Packet Command Injection (2023)](https://www.rapid7.com/blog/post/ra-cve-2023-28771-analysis/)
- [DrayTek Vigor Login Page Pre-Auth RCE (2022)](https://nvd.nist.gov/vuln/detail/cve-2022-32548)
- [MikroTik Winbox Credential Disclosure to Root (2018)](https://www.tenable.com/blog/MikroTik-routeros-vulnerabilities-there-s-more-to-cve-2018-14847)

### Cameras, NAS and Printers

- [Canon Small Office Printer Network RCE (2026)](https://jvn.jp/en/vu/JVNVU99107852/)
- [Brother Printer Default Password Generation Bypass (2025)](https://www.rapid7.com/blog/post/multiple-brother-devices-multiple-vulnerabilities-fixed/)
- [D-Link NAS Hardcoded Account RCE (2024)](https://www.helpnetsecurity.com/2024/04/08/cve-2024-3273/)
- [RISK:STATION Synology Zero-Click RCE (2024)](https://www.helpnetsecurity.com/2024/11/04/cve-2024-10443/)
- [Zyxel NAS Pre-Auth Command Injection (2023)](https://www.ibm.com/think/x-force/ibm-identifies-zero-day-vulnerability-zyxel-nas-devices)
- [DeadBolt Ransomware via QNAP Photo Station (2022)](https://www.qnap.com/en-us/security-advisory/QSA-22-24)
- [Dahua Login Authentication Bypass (2021)](https://nvd.nist.gov/vuln/detail/CVE-2021-33044)
- [Hikvision Camera Zero-Click Command Injection (2021)](https://www.rapid7.com/blog/post/ra-cve-2021-36260-analysis/)
- [Printing Shellz: Wormable HP Printer RCE (2021)](https://blog.f-secure.com/hp-printer-vulnerabilities)
- [ThroughTek Kalay IoT Camera Takeover (2021)](https://cloud.google.com/blog/topics/threat-intelligence/mandiant-discloses-critical-vulnerability-affecting-iot-devices)
- [WD My Book Live Mass Wipe (2021)](https://www.bleepingcomputer.com/news/security/hackers-use-zero-day-to-mass-wipe-my-book-live-devices/amp/)

### Energy, Drones and Robots

- [DJI Drone Unauthenticated Bluetooth Command Interface (2026)](https://nvd.nist.gov/vuln/detail/CVE-2026-78306)
- [PX4 Autopilot MAVLink Shell Access (2026)](https://nvd.nist.gov/vuln/detail/CVE-2026-1579)
- [Tycon TPDIN Solar Controller Unauthenticated Takeover (2026)](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-09)
- [Universal Robots PolyScope Dashboard Server RCE (2026)](https://www.universal-robots.com/articles/ur/cybersecurity/cve-2026-8153-command-injection-in-the-polyscope-5-dashboard-server/)
- [Vertiv UPS Network Card RCE (2026)](https://blog.claroty.com/team82/research/attacking-ups-network-cards-to-take-down-data-centers)
- [SUN:DOWN: Sungrow, Growatt and SMA Solar Flaws (2025)](https://www.forescout.com/research-labs/sun-down-a-dark-side-to-solar-energy-grids/)
- [Tigo Cloud Connect Advanced Hardcoded Admin Access (2025)](https://www.cisa.gov/news-events/ics-advisories/icsa-25-217-02)
- [Voltronic ViewPower UPS Software Unauthenticated RCE (2025)](https://www.cisa.gov/news-events/ics-advisories/icsa-25-182-05)
- [CyberPower PowerPanel Hardcoded Credentials (2024)](https://cisa.gov/news-events/ics-advisories/icsa-24-123-01)
- [SolarView Compact Exploited Command Injection (2023)](https://www.vulncheck.com/blog/solarview-exploitation)
- [TLStorm: APC Smart-UPS Zero-Click RCE (2022)](https://www.armis.com/research/tlstorm/)

---

## Payment Systems

### ATM Hacking

- [Introduction to ATM Penetration Testing](https://www.youtube.com/watch?v=Ff-0zXTYhuA)
- [Pwning ATMs for Fun and Profit](https://www.youtube.com/watch?v=9cG-JL0LHYw)
- [Jackpotting ATMs Redux - Barnaby Jack](https://www.youtube.com/watch?v=4StcW9OPpPc)
- [Root Shell on Credit Card Terminal](https://stefan-gloor.ch/yomani-hack)

### Payment Village

- [Payment Village](https://www.paymentvillage.org/home)

---

## Tools

### Hardware Tools

- [Bus Pirate](https://www.sparkfun.com/products/12942)
- [Bus Pirate 5: The Swiss ARRRmy Knife of Hardware Hacking](https://eclypsium.com/blog/bus-pirate-5-the-swiss-arrrmy-knife-of-hardware-hacking/)
- [The Shikra](https://int3.cc/products/the-shikra)
- [Attify Badge](https://www.attify-store.com/products/attify-badge-assess-security-of-iot-devices)
- [Flipper Zero](https://flipperzero.one/)
- [HackRF](https://greatscottgadgets.com/hackrf/)
- [RTL-SDR](https://www.rtl-sdr.com/)
- [An In-Depth Look at the ICE-V Wireless FPGA Development Board](https://tomverbeure.github.io/2022/12/27/The-ICE-V-Wireless-FPGA-Board.html)

#### Multi-Purpose

- [Logic Analyzer - Saleae](https://www.saleae.com/)
- [JTAGulator](https://www.adafruit.com/product/1550)
- [EEPROM Reader/SOIC Cable](https://www.sparkfun.com/products/13153)

#### Debug Adapters

- [ST-Link](https://www.st.com/en/development-tools/st-link-v2.html)
- [Segger J-Link](https://www.segger.com/products/debug-probes/j-link/)
- [FTDI-based Adapters](https://ftdichip.com/)
- [Black Magic Probe](https://black-magic.org/)

#### USB

- [FaceDancer21](https://int3.cc/products/facedancer21)
- [RfCat](https://int3.cc/products/rfcat)
- [NullSec Ducky Payloads](https://github.com/bad-antics/nullsec-ducky-payloads) - Rubber Ducky BadUSB payload collection for Windows, macOS and Linux.


#### Flipper Zero

- [NullSec Flipper Suite](https://github.com/bad-antics/nullsec-flipper-suite) - Flipper Zero payload collection for RF, RFID/NFC, BadUSB, infrared and wireless pentesting.
- [PineFlip](https://github.com/bad-antics/pineflip) - Flipper Zero companion app for Linux with screen mirroring, file manager and firmware management.

#### Hak5

- [Hak5 Field Kits](https://hakshop.com/)
- [NullSec Pineapple Suite](https://github.com/bad-antics/nullsec-pineapple-suite) - WiFi Pineapple payload collection for deauth, evil twin, handshake capture and network recon.


### Software Tools

#### Exploitation Frameworks

- [BlueSploit](https://github.com/V33RU/bluesploit)
- [IoTSecFuzz](https://gitlab.com/invuls/iot-projects/iotsecfuzz)
- [PENIOT](https://github.com/yakuza8/peniot)
- [ISF - Industrial Security Framework](https://github.com/w3h/isf)
- [HAL - Hardware Analyzer](https://github.com/emsec/hal)
- [PRET - Printer Exploitation Toolkit](https://github.com/RUB-NDS/PRET)
- [Expliot Framework](https://gitlab.com/expliot_framework/expliot)
- [RouterSploit](https://github.com/threat9/routersploit)
- [Firmware Analysis Toolkit (FAT)](https://github.com/attify/firmware-analysis-toolkit)
- [Shambles: The Next-Generation IoT Reverse Engineering Tool](https://boschko.ca/shambles/)

#### Firmware Analysis

- [Samsung Firmware Magic](https://github.com/chrivers/samsung-firmware-magic)

---

### Fuzzing Tools

- [The art of Fuzzing: Introduction](https://web.archive.org/web/2024/https://bushido-sec.com/index.php/2023/06/19/the-art-of-fuzzing/)
- [A LibAFL Introductory Workshop](https://www.atredis.com/blog/2023/12/4/a-libafl-introductory-workshop)
- [The Blitz Tutorial Lab on Fuzzing with AFL++](https://research.checkpoint.com/2023/the-blitz-tutorial-lab-on-fuzzing-with-afl/)
- [State of Linux Snapshot Fuzzing](https://fuzzinglabs.com/state-of-linux-snapshot-fuzzing/)
- [Fuzzing between the lines in popular barcode software](https://blog.trailofbits.com/2024/10/31/fuzzing-between-the-lines-in-popular-barcode-software/)
- [Boofuzz](https://github.com/jtpereyda/boofuzz)
- [Syzkaller - Kernel Fuzzer](https://github.com/google/syzkaller)
- [parking-game-fuzzer](https://github.com/addisoncrump/parking-game-fuzzer)

#### Fundamentals

- [OWASP Fuzzing Info](https://owasp.org/www-community/Fuzzing)
- [Fuzz Testing of Application Reliability](https://pages.cs.wisc.edu/~bart/fuzz/)
- [FuzzingPaper Collection](https://github.com/wcventure/FuzzingPaper/tree/master/Paper)

#### IoT-Specific Fuzzing

- [Fuzzing ICS Protocols](https://1modm.github.io/Fuzzing_ICS_protocols.html)
- [Fuzzowski - Network Protocol Fuzzer](https://hakin9.org/fuzzowski-the-network-protocol-fuzzer-that-we-will-want-to-use/)
- [FIRM-AFL: High-Throughput IoT Firmware Fuzzing](https://www.usenix.org/conference/usenixsecurity19/presentation/zheng)
- [Snipuzz: Black-box Fuzzing of IoT Firmware](https://arxiv.org/pdf/2105.05445.pdf)
- [Fuzzing IoT Binaries Part 1](https://blog.attify.com/fuzzing-iot-devices-part-1/)
- [Fuzzing IoT Binaries Part 2](https://blog.attify.com/fuzzing-iot-binaries-with-afl-part-ii/)
- [Awesome Embedded Fuzzing](https://github.com/andreia-oca/awesome-embedded-fuzzing)

#### Tools

- [AFL Training Exercises](https://github.com/mykter/afl-training)
- [Frankenstein - Broadcom/Cypress Firmware Emulation for Fuzzing](https://github.com/seemoo-lab/frankenstein)
- [Dr. Memory](https://github.com/DynamoRIO/drmemory)

### Pentesting Operating Systems

- [AttifyOS](https://github.com/adi0x90/attifyos)
- [IoT Penetration Testing OS v1](https://github.com/IoT-PTv)
- [EmbedOS](https://github.com/scriptingxss/EmbedOS)
- [Sigint OS - LTE IMSI Catcher](https://web.archive.org/web/2022/https://www.sigintos.com/)
- [Instant GNU Radio OS](https://github.com/bastibl/instant-gnuradio)
- [Dragon OS - SDR Software](https://www.rtl-sdr.com/dragonos-debian-linux-with-preinstalled-open-source-sdr-software/)
- [Skywave Linux - SDR](https://skywavelinux.com/)
- [Zephyr RTOS](https://www.zephyrproject.org/)
- [Ubuntu LTS](https://www.ubuntu.com/)

### Search Engines

- [Shodan](https://www.shodan.io/)
- [Censys](https://censys.io/)
- [ZoomEye](https://www.zoomeye.org/)
- [BinaryEdge](https://www.binaryedge.io/)
- [Thingful](https://www.thingful.net/)
- [Wigle](https://wigle.net/)
- [Hunter.io](https://hunter.io/)
- [BuiltWith](https://builtwith.com/)
- [Recon-ng](https://github.com/lanmaster53/recon-ng)
- [PublicWWW](https://publicwww.com/)
- [FCC ID Database](https://fccid.io/)
- [CVE PoC Search](https://labs.jamessawyer.co.uk/cves/) - Search public GitHub PoC repositories by CVE ID.

---

## Defensive Security

### Threat Modeling

- [STRIDE Threat Model Guide - Practical DevSecOps](https://www.practical-devsecops.com/what-is-stride-threat-model/)
- [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process)
- [STRIDE-based Threat Modeling for IoT Precision Agriculture](https://arxiv.org/pdf/2201.09493)

#### STRIDE Framework

- [What is STRIDE in Threat Modeling - Security Compass](https://www.securitycompass.com/blog/stride-in-threat-modeling/)
- [Threat Modeling with ATT&CK - MITRE](https://ctid.mitre.org/projects/threat-modeling-with-attack/)
- [What is Threat Modeling - Fortinet](https://www.fortinet.com/resources/cyberglossary/threat-modeling)

#### IoT-Specific Threat Modeling

- [STRIDE Threat Modeling for IoT Smart Home](https://online-journals.org/index.php/i-jim/article/view/52377)
- [STRIDE Threat Modeling for Smart Solar Energy Systems](https://www.mdpi.com/2071-1050/17/6/2386)
- [STRIDE Threat Modeling for IoT Healthcare Systems](https://www.researchgate.net/publication/394711434_STRIDE-Based_Threat_Modeling_and_Risk_Assessment_Framework_for_IoT-enabled_Smart_Healthcare_Systems)
- [STRIDE for IoT Agriculture - IEEE](https://ieeexplore.ieee.org/document/9732597/)

### Secure Development

- [Compiler Options Hardening Guide for C and C++](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html)
- [Linux Hardening Guide](https://madaidans-insecurities.github.io/guides/linux-hardening.html)
- [Docker Security - Step-by-Step Hardening](https://reynardsec.com/en/docker-platform-security-step-by-step-hardening/)
- [How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server)

#### Guidelines and Standards

- [NIST IoT Cybersecurity Framework](https://www.nist.gov/itl/applied-cybersecurity/nist-cybersecurity-iot-program)
- [NIST SP 800-213 - IoT Device Cybersecurity Guidance](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-213.pdf)
- [NISTIR 8259 - Foundational Cybersecurity Activities for IoT Manufacturers](https://nvlpubs.nist.gov/nistpubs/ir/2020/NIST.IR.8259.pdf)
- [ETSI EN 303 645 - Cyber Security for Consumer IoT](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/02.01.01_60/en_303645v020101p.pdf)
- [OWASP IoT Top 10 (2018)](https://owasp.org/www-pdf-archive/OWASP-IoT-Top-10-2018-final.pdf)
- [OWASP IoT Project](https://owasp.org/www-project-internet-of-things/)

#### Hardening Guides

- [IoT Device Hardening Best Practices](https://www.cisa.gov/news-events/news/securing-internet-things-iot)
- [Embedded Linux Hardening](https://embeddedsecurity.io/)
- [Zephyr RTOS Security Features](https://docs.zephyrproject.org/latest/security/index.html)

### Incident Response

- [IoT Forensics and Incident Response](https://www.sans.org/white-papers/?focus-area=digital-forensics)
- [Embedded Device Forensics](https://www.sciencedirect.com/science/article/pii/S2666281720300019)

---

## Learning Resources

### Training Platforms

- [OpenSecurityTraining2](https://p.ost2.fyi/courses)
- [cryptopals](https://cryptopals.com)

### Cheatsheets

- [Hardware Hacking Cheatsheet](https://github.com/arunmagesh/hw_hacking_cheatsheet)
- [Nmap Tutorial](https://github.com/gnebbia/nmap_tutorial)
- [Pentest Hardware Handbook](https://github.com/unprovable/PentestHardware)
- [THC's favourite Tips, Tricks & Hacks](https://github.com/hackerschoice/thc-tips-tricks-hacks-cheat-sheet)
- [Cross Cache Attack CheetSheet](https://u1f383.github.io/linux/2025/01/03/cross-cache-attack-cheatsheet.html)

### Vulnerability Guides

- [OWASP IoT Top 10 2018 Mapping](https://scriptingxss.gitbook.io/owasp-iot-top-10-mapping-project/)
- [Reflecting on OWASP IoT Top 10](https://web.archive.org/web/2020/https://embedi.org/blog/reflecting-upon-owasp-top-10-iot-vulnerabilities/)
- [CVE North Stars](https://cve-north-stars.github.io)
- [IoT Vulnerabilities with CVE and PoC](https://github.com/z1r00/IOT_Vul)
- [Linux Privilege Escalation](https://tbhaxor.com/linux-privilege-escalation/)

### Pentesting Guides

- [Shodan Pentesting Guide](https://web.archive.org/web/2022/https://community.turgensec.com/shodan-pentesting-guide/)
- [Modern Vulnerability Research on Embedded Systems](https://breaking-bits.gitbook.io/breaking-bits/vulnerability-discovery/reverse-engineering/modern-approaches-toward-embedded-research)
- [Awesome Embedded Systems Vulnerability Research](https://github.com/IamAlch3mist/Awesome-Embedded-Systems-Vulnerability-Research)

### YouTube Channels

- [Joe Grand](https://www.youtube.com/@JoeGrand)
- [LiveOverflow](https://www.youtube.com/channel/UClcE-kVhqyiHCcjYwcpfj9w)
- [Binary Adventure](https://www.youtube.com/channel/UCSLlgiYtOXZnYPba_W4bHqQ)
- [EEVBlog](https://www.youtube.com/user/EEVblog)
- [Craig Smith](https://www.youtube.com/channel/UCxC8G4Oeed4N0-GVeDdFoSA)
- [IoTSecurity101](https://www.youtube.com/channel/UCe2mJv2FPRFhYJ7dvNdYR4Q)
- [Besim ALTINOK](https://www.youtube.com/channel/UCnIV7A3kDL4JXJEljpW6TRQ/playlists)
- [Ghidra Ninja](https://www.youtube.com/channel/UC3S8vxwRfqLBdIhgRlDRVzw)
- [Cyber Gibbons](https://www.youtube.com/channel/UC_IYERSoSwdR7AA5P41mYTA)
- [Scanline](https://www.youtube.com/channel/UCaEgw3321ct_PE4PJvdhXEQ)
- [Aaron Christophel](https://www.youtube.com/c/12002230/videos)
- [Valerio Di Giampietro](https://www.youtube.com/c/MakeMeHack)
- [Gamozo Labs - Printer Hacking](https://www.youtube.com/watch?v=2LVtEoQA8Qo)

### Books

#### Hardware Hacking

- [The Hardware Hacking Handbook - Jasper van Woudenberg & Colin O'Flynn (2021)](https://books.google.co.in/books?id=DEqatAEACAAJ)
- [Practical Hardware Pentesting - Jean-Georges Valle (2021)](https://www.packtpub.com/product/practical-hardware-pentesting/9781789619133)
- [Practical Hardware Pentesting 2nd Edition (2023)](https://www.packtpub.com/product/practical-hardware-pentesting-second-edition/9781803249322)
- [Hardware Hacking: Have Fun While Voiding Your Warranty - Joe Grand (2004)](https://www.elsevier.com/books/hardware-hacking/grand/978-1-932266-83-2)
- [Hacking the Xbox - Andrew "bunnie" Huang (2013)](https://www.nostarch.com/xboxfree)
- [The Hardware Hacker - Andrew "bunnie" Huang (2019)](https://nostarch.com/hardwarehackerpaperback)
- [The Art of PCB Reverse Engineering - Keng Tiong (2015)](https://www.amazon.in/Art-Pcb-Reverse-Engineering-Unravelling/dp/1499323441)
- [Manual PCB-RE: The Essentials - Keng Tiong (2021)](https://www.amazon.in/Manual-PCB-RE-Essentials-Keng-Tiong/dp/B0974Z3NDS)
- [Hardware Security Training, Hands-on! (2023)](https://link.springer.com/book/10.1007/978-3-031-31034-8)
- [Hardware Security: Challenges and Solutions (2025)](https://www.amazon.in/Hardware-Security-Challenges-Ashutosh-Mishra/dp/3031812123)
- [Mastering Hardware Hacking (2025)](https://www.amazon.in/Hacking-Machine-Engineering-Hardware-Embedded/dp/B0F29WV5HF)
- [Ultimate Hardware Hacking Gear Guide](https://github.com/jcldf/ultimate-hardware-hacking-gear-guide-)
- [Microcontroller Exploits (2024)](https://nostarch.com/microcontroller-exploits)
- [Engineering Secure Devices - Dominik Merli (2024)](https://nostarch.com/engineering-secure-devices)
- [Cryptography and Embedded Systems Security - Hou & Breier (2024)](https://link.springer.com/book/10.1007/978-3-031-62205-2)

#### Firmware and Reverse Engineering

- [The Firmware Handbook - Jack Ganssle (2004)](https://www.amazon.com/Firmware-Handbook-Embedded-Technology/dp/075067606X)
- [Learning Linux Binary Analysis - Ryan O'Neill (2016)](https://www.packtpub.com/en-bg/product/learning-linux-binary-analysis-9781782167112)
- [Fuzzing Against the Machine (2023)](https://www.packtpub.com/product/fuzzing-against-the-machine/9781804614976)
- [Practical Fuzzing - Rowan Hart (2026)](https://www.booksamillion.com/p/Practical-Fuzzing/Rowan-Hart/9781718504585)
- [Rootkits and Bootkits - Matrosov, Rodionov, Bratus (2019)](https://nostarch.com/rootkits)
- [Ghidra Software Reverse Engineering 2nd Edition (2025)](https://www.amazon.in/Ghidra-Software-Reverse-Engineering-Beginners-Second/dp/B0DJGQ91R5)
- [The Ghidra Book 2nd Edition - Nance & Eagle (2026)](https://nostarch.com/ghidra-book-2e)
- [The Definitive Handbook on Reverse Engineering Tools (2025)](https://www.amazon.in/Definitive-Handbook-Reverse-Engineering-Tools-ebook/dp/B0F29HLW5B)
- [x86 Software Reverse-Engineering, Cracking, and Counter-Measures - Domas & Domas (2024)](https://www.wiley.com/en-us/x86+Software+Reverse-Engineering,+Cracking,+and+Counter-Measures-p-9781394199884)
- [Fuzzing Android - Zawawy, Rodionov et al. (2026)](https://nostarch.com/fuzzing-android)
- [From Day Zero to Zero Day - Eugene Lim (2025)](https://nostarch.com/zero-day)
- [The Spacecraft Hacker's Handbook - Olchawa & Starcik (2026)](https://nostarch.com/spacecraft-hackers-handbook)

#### IoT Security

- [Abusing the Internet of Things - Nitesh Dhanjani (2015)](https://www.amazon.in/Abusing-Internet-Things-Blackouts-Freakouts-ebook/dp/B013VQ7N36)
- [IoT Penetration Testing Cookbook - Aaron Guzman & Aditya Gupta (2017)](https://www.packtpub.com/networking-and-servers/iot-penetration-testing-cookbook)
- [Practical IoT Hacking: The Definitive Guide (2021)](https://nostarch.com/practical-iot-hacking)
- [PatrIoT: Practical and Agile Threat Research for IoT (2022)](https://link.springer.com/article/10.1007/s10207-022-00633-3)
- [The Embedded Linux Security Handbook - St. Onge & Krishnan (2025)](https://www.packtpub.com/en-us/product/the-embedded-linux-security-handbook-9781835885659)
- [Securing Smart Things - Massimo Nardone (2026)](https://link.springer.com/book/10.1007/979-8-8688-2367-1)

#### Wireless and RF

- [Inside Radio: An Attack and Defense Guide - Qing Yang, Lin Huang (2018)](https://books.google.co.in/books?id=71NSDwAAQBAJ)
- [Hack the Airwaves: Advanced BLE Exploitation (2023)](https://www.amazon.in/Hack-Airwaves-Exploitation-Techniques-Cybersecurity/dp/B0CFX2S4ZM)
- [Practical SDR - David Clark & Paul Clark (2025)](https://nostarch.com/practical-sdr)
- [The Art of ARM Assembly, Volume 1 - Randall Hyde (2025)](https://nostarch.com/art-arm-assembly-volume-1)
- [The Wireless Cookbook - Bill Zimmerman (2026)](https://nostarch.com/wireless-cookbook)

#### Embedded and Mobile

- [Linksys WRT54G Ultimate Hacking - Paul Asadoorian (2007)](https://www.amazon.com/Linksys-WRT54G-Ultimate-Hacking-Asadoorian/dp/1597491667)

#### NFC/RFID

- [Near Field Communication (NFC): From Theory to Practice (2012)](https://www.amazon.in/Near-Field-Communication-NFC-Practice/dp/1119971098)
- [Proxmark3 for Absolute Beginners, 2026 Edition - Gareth Holbrook (2026)](https://www.thriftbooks.com/w/proxmark3-for-absolute-beginners-2026-edition-a-simple-clear-no-stress-introduction-to-rfid--nfc-security-testing_gareth-holbrook/57677388/)
- [Security Issues in Mobile NFC Devices - Michael Roland (2024)](https://link.springer.com/book/10.1007/978-3-319-15488-6)

#### Automotive Security

- [The Car Hacker's Handbook - Craig Smith (2016)](https://nostarch.com/carhacking)
- [Building Secure Automotive IoT Applications - Oka et al. (2024)](https://www.packtpub.com/en-us/product/building-secure-automotive-iot-applications-9781835465509)
- [Offensive Automotive Cybersecurity - Nasser & Oka (2025)](https://www.packtpub.com/en-us/product/offensive-automotive-cybersecurity-9781836648628)
- [Automotive Cybersecurity: Protecting Connected and Autonomous Vehicles (2026)](https://he.kendallhunt.com/product/automotive-cybersecurity-protecting-connected-and-autonomous-vehicles)

#### Industrial and General Security

- [Gray Hat Hacking 5th Edition (2018)](https://www.amazon.in/Gray-Hat-Hacking-Ethical-Handbook-ebook/dp/B07D3J9J4H)
- [Black Hat Python 2nd Edition (2021)](https://nostarch.com/black-hat-python-2nd-edition)
- [Attacking Network Protocols - James Forshaw (2017)](https://nostarch.com/networkprotocols)
- [Securing Industrial Control Systems - Rahman et al. (2026)](https://www.amazon.com/Securing-Industrial-Control-Systems-Technologies/dp/303203017X)
- [Incident Management for Industrial Control Systems - Durgesh Kalya (2026)](https://www.oreilly.com/library/view/incident-management-for/9781835469712/)

#### White Papers and Reports

- [IOActive: State of Silicon Chip Hacking 2025](https://info.ioactive.com/acton/fs/blocks/showLandingPage/a/34793/p/p-009c/t/page/fm/0)

---

### IoT Series

- [IoT Series I-IV](https://www.artresilia.com/iot-series-i-are-people-ready-to-go/)
- [Intro to Embedded RE Series](https://voidstarsec.com/blog/intro-to-embedded-part-1)

## Labs and CTFs

### Vulnerable Applications

- [DVID - Damn Vulnerable IoT Device](https://github.com/Vulcainreo/DVID)
- [IoTGoat - Vulnerable OpenWrt Firmware](https://github.com/scriptingxss/IoTGoat)
- [BLE CTF](https://github.com/hackgnar/ble_ctf)
- [Microcorruption](https://microcorruption.com/login)
- [ARM-X CTF](https://github.com/therealsaumil/armx)

#### Hardware

- [Hardware Hacking 101](https://github.com/rdomanski/hardware_hacking)
- [Damn Vulnerable Safe](https://insinuator.net/2016/01/damn-vulnerable-safe/)
- [Sticky Fingers DV-Pi](https://web.archive.org/web/2022/https://whitedome.com.au/re4son/sticky-fingers-dv-pi/)

#### Industrial

- [Damn Vulnerable Chemical Process](https://github.com/satejnik/DVCP-TE)
- [Damn Vulnerable SS7 Network](https://www.blackhat.com/asia-17/arsenal.html#damn-vulnerable-ss7-network)

#### VoIP

- [Hacklab VulnVoIP](https://www.vulnhub.com/entry/hacklab-vulnvoip,40/)

### CTF Competitions

- [RHme Series (2015-2017)](https://github.com/Riscure/RHme-2015)
- [IoT Village CTF](https://www.iotvillage.org/)
  
---

#### Hardware CTFs

- [RHme-2016](https://github.com/Riscure/Rhme-2016)
- [RHme-2017](https://github.com/Riscure/Rhme-2017)

#### IoT CTFs


#### Embedded/Firmware CTFs

- [Emulate to Exploitate](https://exploitthis.ctfd.io)

#### ARM CTFs

- [Azeria Labs ARM Challenges](https://azeria-labs.com/writing-arm-assembly-part-1/)

### Continuous Learning Platforms

- [Hack The Box](https://www.hackthebox.eu/)
- [Root Me](https://www.root-me.org/)
- [Pwnable.kr](https://pwnable.kr/)
- [CTFtime](https://ctftime.org/)

### Lab Setup

- [Webthings Gateway - Raspberry Pi](https://webthings.io/)

---

## Research and Community

### Technical Research

- [Dropcam Hacking](https://www.defcon.org/images/defcon-22/dc-22-presentations/Moore-Wardle/DEFCON-22-Colby-Moore-Patrick-Wardle-Synack-DropCam-Updated.pdf)
- [LED Light Hacking](https://youtu.be/Nnb2ct3hc68)
- [PS4 Jailbreak Status](https://wololo.net/ps4-jailbreak-ps4-cfw4dummies/)
- [Lenovo Watch X Privacy Issues](https://www.checkmarx.com/blog/lenovo-watch-watching-you/)
- [Smart Scale Privacy Issues](https://www.checkmarx.com/blog/smart-scale-privacy-issues-iot/)
- [Besder IP Camera Security Analysis](https://github.com/KostasEreksonas/Besder-6024PB-XMA501-ip-camera-security-investigation)

### Blogs

- [Team82 Research](https://claroty.com/team82/research)
- [Voidstarsec](https://voidstarsec.com/blog/)
- [wrongbaud](https://wrongbaud.github.io/)
- [Firmware Analysis](https://fwanalysis.blogspot.com/)
- [Exploitee.rs](https://www.exploitee.rs/)
- [Payatu Blog](https://payatu.com/blog/)
- [Raelize Blog](https://raelize.com/blog/)
- [JCJC Dev](https://jcjc-dev.com/)
- [W00tsec](https://w00tsec.blogspot.in/)
- [Devttys0](https://www.devttys0.com/)
- [Embedded Bits](https://embeddedbits.org/)
- [Keenlab](https://keenlab.tencent.com/en/)
- [Courk.cc](https://courk.cc/)
- [IoT Security Wiki](https://iotsecuritywiki.com/)
- [Cybergibbons](https://cybergibbons.com/)
- [Firmware.RE](https://firmware.re/)
- [K3170makan](https://k3170makan.medium.com/)
- [Tclaverie](https://blog.tclaverie.eu/)
- [Besimaltinok](https://web.archive.org/web/2022/http://blog.besimaltinok.com/category/iot-pentest/)
- [Ctrlu](https://ctrlu.net/)
- [IoT Pentest](https://iotpentest.com/)
- [Duo Decipher](https://duo.com/decipher/)
- [Sp3ctr3](https://www.sp3ctr3.me)
- [0x42424242](https://blog.0x42424242.in/)
- [Dantheiotman](https://dantheiotman.com/)
- [Danman](https://blog.danman.eu/)
- [Quentinkaiser](https://quentinkaiser.be/)
- [Quarkslab](https://blog.quarkslab.com)
- [Ice9](https://blog.ice9.us/)
- [F-Secure Labs](https://labs.f-secure.com/)
- [MG.lol](https://mgsloan.com/posts/)
- [CJHackerz](https://cjhackerz.net/)
- [Bunnie's Blog](https://github.com/sponsors/bunnie/)
- [Synacktiv Publications](https://www.synacktiv.com/publications.html)
- [Cr4.sh](https://blog.cr4.sh/)
- [Ktln2](https://ktln2.org/)
- [Naehrdine](https://naehrdine.blogspot.com/)
- [Limited Results](https://limitedresults.com/)
- [Fail0verflow](https://fail0verflow.com/blog/)
- [Exploit Security](https://www.exploitsecurity.io/blog)
- [Attify Blog](https://blog.attify.com)
- [Jilles.com](https://jilles.com/)
- [Syss Tech Blog](https://blog.syss.com/)
- [HardBreak Wiki](https://www.hardbreak.wiki/)
- [8ksec](https://8ksec.io/)
- [Starlabs](https://starlabs.sg/blog/)
- [boschko.ca](https://boschko.ca/)
- [0xtriboulet](https://steve-s.gitbook.io/0xtriboulet)
- [Nozomi Networks](https://www.nozominetworks.com/blog/)

### Community Platforms

- [IoTSecurity101 Telegram](https://t.me/iotsecurity1011)
- [IoTSecurity101 Reddit](https://www.reddit.com/r/IoTSecurity101/)
- [Hardware Hacking Telegram](https://t.me/hardwareHackingBrasil)

### Villages

- [RF Hackers](https://rfhackers.com/)

### Researchers to Follow

- [Jilles](https://twitter.com/jilles_com)
- [Joe Fitz](https://twitter.com/securelyfitz)
- [Aseem Jakhar](https://twitter.com/aseemjakhar)
- [Cybergibbons](https://twitter.com/cybergibbons)
- [Jasper](https://twitter.com/jzvw)
- [Dave Jones](https://twitter.com/eevblog)
- [bunnie](https://twitter.com/bunniestudios)
- [Ilya Shaposhnikov](https://twitter.com/drakylar)
- [Mark C.](https://twitter.com/LargeCardinal)
- [Aaron Guzman](https://twitter.com/scriptingxss)
- [Yashin Mehaboobe](https://twitter.com/YashinMehaboobe)
- [Arun Magesh](https://www.linkedin.com/in/marunmagesh)
- [Mr-IoT](https://twitter.com/v33riot)
- [QKaiser](https://twitter.com/qkaiser)
- [9lyph](https://twitter.com/9lyph)

---

### Device-Specific Research

#### Cameras

- [ARLO: I'M WATCHING YOU](https://www.synacktiv.com/en/publications/arlo-im-watching-you)
- [Hacking a Tapo TC60 Camera](https://medium.com/@two06/hacking-a-tapo-tc60-camera-e6ce7ca6cad1)
- [Rooting a Hive Camera](https://boredpentester.com/rooting-hive-ip-cameras/)
- [Pwn2Own: Synology BC500 IP Camera](https://claroty.com/team82/research/pivoting-from-wan-to-lan-synology-bc500-ip-camera)
- [Turning Camera Surveillance on its Axis](https://claroty.com/team82/research/turning-camera-surveillance-on-its-axis)
- [Pwn2Own Ireland 2024 - Ubiquiti AI Bullet](https://blog.compass-security.com/2025/06/pwn2own-ireland-2024-ubiquiti-ai-bullet/)

#### Smart Home Devices

- [Hacking a Smart Home Device](https://jmswrnr.com/blog/hacking-a-smart-home-device)
- [The Silent Spy Among Us: Smart Intercom Attacks](https://claroty.com/team82/research/the-silent-spy-among-us-modern-attacks-against-smart-intercoms)
- [Pwnassistant - Home Assistant RCE](https://www.elttam.com/blog/pwnassistant/)
- [Hacking Sonoff Smart Home IoT Device](https://jerinsunny.github.io/blogs/iotsecurity/2025/01/03/sonoff-firmware-extraction.html)

#### Smart Speakers

- [Turning Google smart speakers into wiretaps for $100k](https://downrightnifty.me/blog/2022/12/26/hacking-google-home.html)
- [Smart Speaker Shenanigans: Making the Sonos ONE Sing its Secrets](https://conference.hitb.org/files/hitbsecconf2023ams/materials/D2T1%20-%20Smart%20Speaker%20Shenanigans%20-%20Making%20the%20SONOS%20One%20Sing%20Its%20Secrets%20-%20Peter%20Geissler.pdf)
- [Listen Up: Sonos Over-The-Air Remote Kernel Exploitation and Covert Wiretap](https://www.nccgroup.com/media/uzbp3ttw/bhus24_sonos_whitepaper.pdf)
- [Streaming Zero-Fi Shells to Your Smart Speaker](https://blog.ret2.io/2025/06/11/pwn2own-soho-2024-sonos-exploit/)

#### Printers

- [Pwning a Brother labelmaker, for fun and interop!](https://sdomi.pl/weblog/20-pwning-a-labelmaker/)
- [lexmark printer haxx](https://github.com/blasty/lexmark)
- [Pwn2Own Ireland 2024: Canon imageCLASS MF656Cdw](https://neodyme.io/en/blog/pwn2own-2024_canon_rce/)
- [Print Scan Hacks: Brother devices](https://assets.contentstack.io/v3/assets/blte4f029e766e6b253/blt6495b3c6adf2867f/685aa980a26c5e2b1026969c/vulnerability-disclosure-whitepaper.pdf)

#### Drones

- [DJI Mavic 3 Drone Research: Firmware Analysis](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-1-firmware-analysis)
- [DJI Mavic 3 Drone Research: Vulnerability Analysis](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-2-vulnerability-analysis)
- [DJI - The ART of obfuscation](https://blog.quarkslab.com/dji-the-art-of-obfuscation.html)
- [Local Privilege Escalation on the DJI RM500 Smart Controller](https://icanhack.nl/blog/dji-rm500-privilege-escalation/)

#### Kitchen Appliances

- [Let Me Cook You a Vulnerability: Exploiting the Thermomix TM5](https://www.synacktiv.com/en/publications/let-me-cook-you-a-vulnerability-exploiting-the-thermomix-tm5)

#### NAS Devices

- [A Pain in the NAS: Synology DS920+ Edition](https://claroty.com/team82/research/a-pain-in-the-nas-exploiting-cloud-connectivity-to-pwn-your-nas-synology-ds920-edition)
- [Weekend Destroyer - RCE in Western Digital PR4100 NAS](https://www.flashback.sh/blog/weekend-destroyer-wd-pr4100-rce)
- [Exploiting the Synology TC500 at Pwn2Own Ireland 2024](https://blog.infosectcbr.com.au/2025/08/01/exploiting-the-synology-tc500-at-pwn2own-ireland-2024/)

#### Game Consoles

- [Hacking the Nintendo DSi Browser](https://farlow.dev/2023/03/02/hacking-the-nintendo-dsi-browser)
- [mast1c0re: Exploiting the PS4 and PS5 through a game save](https://mccaulay.co.uk/mast1c0re-introduction-exploiting-the-ps4-and-ps5-through-a-gamesave/)
- [Being Overlord on the Steam Deck with 1 Byte](https://blog.quarkslab.com/being-overlord-on-the-steam-deck-with-1-byte.html)
- [Hacking the XBox 360 Hypervisor](https://icode4.coffee/?p=1047)

#### Phones/Tablets

- [Pixel 6 Bootloader Series](https://eshard.com/posts/pixel6_bootloader)
- [Solo: A Pixel 6 Pro Story](https://starlabs.sg/blog/2025/06-solo-a-pixel-6-pro-story-when-one-bug-is-all-you-need/)
- [Gaining kernel code execution on an MTE-enabled Pixel 8](https://github.blog/2024-03-18-gaining-kernel-code-execution-on-an-mte-enabled-pixel-8/)
- [Bypassing MTE with CVE-2025-0072](https://github.blog/security/vulnerability-research/bypassing-mte-with-cve-2025-0072/)
- [Debugging the Pixel 8 kernel via KGDB](https://xairy.io/articles/pixel-kgdb)
- [A First Glimpse of the Starlink User Terminal](https://www.darknavy.org/blog/a_first_glimpse_of_the_starlink_user_ternimal/)
- [Diving into Starlink's User Terminal Firmware](https://blog.quarkslab.com//starlink.html)

### TrustZone and TEE Research

- [ARM TrustZone: pivoting to the secure world](https://blog.thalium.re/posts/pivoting_to_the_secure_world/)
- [TEE Reversing](https://github.com/enovella/TEE-reversing)
- [A Deep Dive into Samsung's TrustZone - Parts 1-3](https://blog.quarkslab.com/a-deep-dive-into-samsungs-trustzone-part-1.html)
- [Researching Xiaomi's TEE](https://research.checkpoint.com/2022/researching-xiaomis-tee/)
- [Kinibi TEE: Trusted Application Exploitation](https://www.synacktiv.com/en/publications/kinibi-tee-trusted-application-exploitation.html)
- [Reversing Samsung's H-Arx Hypervisor Framework](https://dayzerosec.com/blog/2025/03/08/reversing-samsungs-h-arx-hypervisor-part-1.html)
- [EL3vated Privileges: Glitching Google WiFi Pro from Root to EL3](https://raelize.com/upload/research/2025/Hw_io-USA-2025_EL3vated-Privileges-Glitching-Google-Wifi-Pro-from-Root-to-EL3_v1.0.pdf)

### Pwn2Own Research

- [Your not so "Home Office" - SOHO Hacking at Pwn2Own](https://conference.hitb.org/files/hitbsecconf2023ams/materials/D1T1%20-%20Your%20Not%20So%20Home%20Office%20-%20Soho%20Hacking%20at%20Pwn2Own%20-%20McCaulay%20Hudson%20&%20Alex%20Plaskett.pdf)
- [Pwn2Own Toronto 2023 Series - Parts 1-5](https://blog.compass-security.com/2024/03/pwn2own-toronto-2023-part-1-how-it-all-started/)
- [Pwn2Own: WAN-to-LAN Exploit Showcase](https://claroty.com/team82/research/pwn2own-wan-to-lan-exploit-showcase)

---

## MCP / AI Agent

### Bluetooth Reverse Engineering

- [bt-re-mad-skillz](https://github.com/darkmentorllc/bt-re-mad-skillz) - LLM skills for Bluetooth Controller firmware RE at the HCI layer, for Claude Code and ChatGPT/Codex.

### Network Traffic Auditing

- [iotaudit](https://github.com/emirmrkaljevic/iotaudit) - CLI and MCP server that audits your own smart home devices locally: cloud destinations and countries, unencrypted traffic, open ports, UPnP port forwards and an A-F grade per device.

---

## Contributing
Contributions welcome. Submit a PR with new resources following the existing structure.


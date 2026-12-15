# Ticket 3 — Fixing the Network on the Windows VM

Arsen Yermakanov, CYB-5 · 15.12.2026

The Linux part was skipped — per the instructor, only the Windows part is done.

## Problem

The Windows VM (UTM) has no network: `ping 8.8.8.8` returns "transmit failed. General failure".

## Step 1. Check the IP address

`ipconfig` — the Ethernet adapter has the address 169.254.114.117 and no IPv4 gateway. Windows assigns a 169.254.x.x address by itself when it fails to get an IP from DHCP.

![Step 1](step1.png)

## Step 2. Find the cause

`ipconfig -renew` failed ("no adapter is in the state permissible for this operation"). `netsh interface ip show config` showed the cause: the Ethernet adapter has `DHCP enabled: No`.

![Step 2](step2.png)

## Step 3. Enable DHCP

```
netsh interface ip set address ethernet dhcp
netsh interface ip set dns ethernet dhcp
```

Both commands completed without errors.

![Step 3](step3.png)

## Step 4. Check the new IP address

`ipconfig` — now IPv4 is 192.168.64.4, subnet mask 255.255.255.0, gateway 192.168.64.1.

![Step 4](step4.png)

## Step 5. Check the internet connection

`ping 134744072` (this is 8.8.8.8 written as a single number) — replies came back from 8.8.8.8, the network works.

![Step 5](step5.png)

## Result

DHCP was disabled on the network adapter, so Windows could not get an IP address. After enabling DHCP for both the address and DNS, the VM got an IP and can reach the internet.

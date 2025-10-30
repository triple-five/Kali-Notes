# Kali-Notes

Quick reference for my Kali Linux setup and common commands.

## Tools installed
- nmap, wireshark, netcat, john, hydra, metasploit-framework

## Useful commands
- Update: `sudo apt update && sudo apt upgrade -y`
- Start services: `sudo service postgresql start && sudo msfdb init`
- List interfaces: `ip a`
- Basic nmap scan: `nmap -sC -sV -oN quick.txt 192.168.1.1/24`
- Capture packets: `sudo tcpdump -i wlan0 -w capture.pcap`
- Transfer file: `nc -lvp 4444 > file.bin` (receiver) / `nc host 4444 < file.bin` (sender)

## Notes
- Use VMs (Kali + target) on an isolated network.
- Screenshot: `screenshots/kali-setup.png`

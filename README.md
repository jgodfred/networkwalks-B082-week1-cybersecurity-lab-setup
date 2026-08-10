# NetworkWalks B082 - Week 1 Cybersecurity Lab Setup

## Introduction

This repository contains my work for the NetworkWalks B082 Week 1 Cybersecurity Lab Setup.

The purpose of this lab was to prepare a cybersecurity laboratory environment using VirtualBox and Kali Linux, configure the required network settings, and verify that the environment was ready for cybersecurity practical activities.

---

## Lab Requirements

The main tools used in this setup were:

- Oracle VirtualBox
- Kali Linux
- 7-Zip
- GitHub
- NAT Network

---

## Step 1: Install 7-Zip

I downloaded and installed 7-Zip for extracting compressed files used during the lab setup.

7-Zip was downloaded from the official website:

https://7-zip.org/download.html

### Installation Process

1. Opened the official 7-Zip download page.
2. Downloaded the Windows 64-bit version.
3. Opened the downloaded installer.
4. Completed the installation.

### Screenshot

_Add screenshot of the 7-Zip installation or downloaded 7-Zip file here._

---

## Step 2: Install and Set Up VirtualBox

Oracle VirtualBox was used to create and run the virtual machine required for the cybersecurity laboratory.

### Setup Process

1. Opened Oracle VirtualBox.
2. Created/configured the Kali Linux virtual machine.
3. Started the Kali Linux virtual machine.
4. Verified that Kali Linux could boot successfully.

### Screenshot
<img width="1437" height="772" alt="image" src="https://github.com/user-attachments/assets/44d53ff2-2476-47ac-969b-0497fdbe2b89" />


## Step 3: Install and Configure Kali Linux

Kali Linux was used as the operating system for the cybersecurity laboratory.

### Setup Process

1. Started the Kali Linux virtual machine in VirtualBox.
2. Logged into Kali Linux.
3. Verified that the Kali Linux desktop was working.
4. Opened the terminal to perform the required network configuration.

### Screenshot
<img width="1920" height="920" alt="image" src="https://github.com/user-attachments/assets/e8ddb26c-c42d-4c2c-bf13-d6ec3070e4d6" />

## Step 4: Create a NAT Network

A NAT Network was created in VirtualBox as required by the lab instructions.

### Network Configuration

The NAT Network was configured with the following IPv4 network:

```text
10.0.0.0/24

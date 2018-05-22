### Short Name
Create and deploy a financial microservice to Linux on Z using IBM Cloud Private

## Short Description
Create and deploy a Linux virtual machine and its encryption monitoring on LinuxONE and ready to perform cryptography at speed and volume.

## Offering Type
LinuxONE | Cryptography

## Introduction
Most of organization recognizes that IT security today is one of their biggest challenge. Encryption is so far the best way to protect both data at rest and in motion. However, encryption is always associated to slow or CPU overhead, but not with IBM LinuxONE machine designed to enable Pervasive Encryption. What would you do with a machine that is able to encryption up to 14GB of data with a single core?

## Author
By Guillaume Hoareau

## Code
https://github.com/guikarai/ELK-CPACF

## Demo
link to demo video
Video
link to youtube video

## Overview
A provisioned instance of a Linux Virtual machine hosted on a LinuxONE can help you to achieve up to 14GB of encryption per second. Moreover, it is possible to monitor operations offloaded on the hardware crypto accelerators. If offload monitoring is not user-friendly, it is possible to magnify it thanks to an ELK (Elasticksearch / Logstash / Kibana) implementation.

This Journey uses openssl to stimulate massive data encryption in a Linux virtual machine running on LinuxONE. ELK will be used to create a hardware crypto dashboard.

## Flow
1. The user deploys a linux virutal machine instance.
2. The user installs and runs some of the Pervasive Encryption consumable features.
3. The user installs an ELK stack.
4. The user creates a script to collect hardware cryptographic offload monitoring and to push it to a running Elasticsearch instance.
5. The user to create a very simple dashboard with Kibana.

## Included components
IBM LinuxOne
openSSL
Elasticsearch
Logstach
Kibana

## Blog
https://github.com/guikarai/

## Links
Hands : description

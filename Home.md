### Short Name
Create and deploy a dashboard using IBM Cloud Private to monitor LinuxONE crypto activity.

## Short Description
Create and deploy a Linux virtual machine on IBM LinuxONE. This LinuxONE guest will be tune to be ready to perform cryptography at speed and volume. From there, the encryption activity to be monitored and displayed via an ELK dashboard deploy on ICP.

## Offering Type
LinuxONE | Cryptography | ICP

## Introduction
Most of organization recognizes that IT security today is one of their biggest challenge. Encryption is so far the best way to protect both data at rest and in motion. However, encryption is always associated to slow or CPU overhead, but not with IBM LinuxONE machine designed to enable Pervasive Encryption. What would you do with a machine that is able to encryption up to 14GB of data with a single core?

## Author
By Guillaume Hoareau

## Code
https://github.com/guikarai/ELK-CPACF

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

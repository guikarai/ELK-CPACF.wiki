### Short Name
Create and deploy a financial microservice to Linux on Z using IBM Cloud Private

## Short Description
Create and deploy a financial microservice to Linux on Z using IBM Cloud Private to drive DevSecOps in LinuxOne.

## Offering Type
LinuxOne | Private Cloud | microsercice | DevOps

## Introduction
The banking industry recognizes that a public cloud yields benefits but the banks are wary of loss of control or possible security and compliance challenges. Private clouds are at the core of such initiative, allowing banks and financial institutions to leverage existing assets combined with the latest innovations, and providing a DevSecOps mechanism to quickly and efficiently develop applications and deploy microservices into the legacy system.

## Author
By Alexis Chretienne, Manuel Russello and Yann Kindelberger

## Code
https://github.com/IBM/ICp-banking-microservices

## Demo
link to demo video
Video
link to youtube video

## Overview
Private cloud can address these challenges by delivering a fully customizable, secured by design solution including a robust management. It offers the benefits of a public cloud, including rapid deployment and scalability plus ease of use and elasticity, but also provides greater control, increased performance, predictable costs, tighter security and flexible management options. Customize it to your unique needs and security requirements.

The IBM Cloud Private solution delivers an platform designed to adhere to the best practices of developing Microservices application by enabling cloud native development including Docker containers and Kubernetes.

This Journey uses a hybrid cloud architecture to deploy a banking microservice in LinuxOne. This microservice accesses a simulated retail bank applications on an IBM Z Mainframe via banking APIs.

## Flow


The user deploys the application based microservice on the worker Node on Linux on Z using IBM Cloud Private.
The user installs and runs an instance of his microservice from IBM Cloud Private. The application calls a banking API published in API Connect.
API Connect calls the back-end Z Mainframe through a banking API published in z/OS Connect EE.
z/OS Connect EE calls the Account Management System (AMS) running in CICS. A COBOL program processes the request and returns banking data. Finally, banking data are sent back to microservice application in the Worker Node on Linux on Z.
Included components
IBM LinuxOne
IBM Cloud Private
IBM Z Mainframe
IBM z/OS Connect Enterprise Edition
IBM CICS Tansaction Server
IBM Db2
Featured technologies
microservice
IBM LinuxOne
IBM Cloud Private

## Blog
Blog Title
Blog Author
Blog Content

## Links
title: description

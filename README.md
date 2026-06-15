# Cisco Routing Practical Assignment

The `.pkt` files are available at the following repository: **Cisco-Routing-Practical**

## Overview
This repository contains the Packet Tracer `.pkt` files for a networking practical assignment. Basically, it’s a setup of three interconnected routers (Kandy, Colombo, and Galle) where I configured different routing methods to get the whole network communicating properly.

## What I Configured
Here is a quick breakdown of what I actually did in these files:

* **Basic Device Security:** Started off by locking down the physical router access with console passwords and setting up proper hostnames so the CLI is easy to navigate.
* **Static Routing:** Manually mapped out the IP routes. I configured the exact next-hop IPs so the routers knew exactly where to forward the traffic. It works fine for a small setup, but it definitely highlighted how tedious manual routing can be.
* **Dynamic Routing (RIPv2 & EIGRP):** Moved on to the automated side of things. I set up RIP version 2 first, and then swapped over to EIGRP using Autonomous System 10. Instead of manually typing routes, the routers just talked to their neighbors and built their own internal routing maps automatically. 

## Verification
To make sure everything was actually working, I verified the routing tables using the CLI and ran ping tests from the PCs across the different subnets. Getting those successful ping replies proved the end-to-end connection was completely solid under all the different routing protocols.

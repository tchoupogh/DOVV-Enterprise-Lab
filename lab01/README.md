# Lab01 - Secure Branch Edge (DOVV Retail, Branch 01)

## Goal
Build a secure branch edge for the fictional company DOVV Retail using a Cisco ASAv firewall in Cisco CML.

## Topology
- ISP-R1: simulated internet router
- FW-EDGE: Cisco ASAv (ASA 9.24), branch firewall
- SW1: access switch with VLAN trunk to the firewall
- PC: Alpine Linux client on the STAFF VLAN
- SRV-01: Ubuntu web server on the SERVERS VLAN

## Addressing
- Outside: 203.0.113.0/30
- VLAN 10 STAFF: 10.10.10.0/24 (security-level 100)
- VLAN 20 SERVERS: 10.10.20.0/24 (security-level 50)

## What I configured
- ASA interfaces, subinterfaces and security levels
- Trunk between SW1 and FW-EDGE
- NAT for internet access
- STAFF to SERVERS allowed, SERVERS to STAFF blocked
- SSH management on the ASA with a local user

## Verification
- wget from the PC to the SRV-01 web server
- show conn to see the stateful connection table
- packet-tracer to prove allow and deny decisions

## Files
- topology-sanitized.yaml: CML lab export

## Security note
Password hashes and serial numbers were replaced with <Removed> before publishing.

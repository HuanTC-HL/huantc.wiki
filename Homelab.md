# Welcome to the huantc wiki!
This is knowledge drawn from practice and I rewrite it every day to keep for myself, so this resource is limited, everyone can watch it for fun, if there are any errors, please forgive me. . Thanks to everyone !!!

# Infrastructure 
## Project to replace switching equipment for external enterprise systems
### Step 1: Plan prepare
- Survey connection diagrams between network devices in systems `Port, Cable LAN`
- Survey the configuration of the device network
- Learn about information about the new device, how to configure settings on the new device
- Check and test new equipment `warranty information, source, origin, brand,...`
- Check and copy the active configuration on enterprise devices
- Prepare supporting equipment such as `labeling machine, tape, multi-purpose tool set, lan cable, 3m console cable, laptop, RJ45 network bead cap, RJ45 network head box, network cable tester...`
- The configuration settings on the new device are the same as the current one on the active business side
- Simulator tested in the office to see if the configuration worked properly
- Check how much `U` the device takes up, check and arrange it properly in the rack.
### Step 2: Start engineering the project
- Label the Cables attached to the Port in order to convert the port from the old device to the new device `Example: Cable numbered 39 is attached to Server IBM 1 (which may be attached to Port #1 on the device) So i will number 1 and paste it on the cable.`
- Install the new equipment in the appropriate rack as previously arranged and marked
- Switch ports have been numbered 1,2,3,4... attach to the new devices according to the planned and diagram
- Remove the network cable management bars and avoid damaging the current running network cables
### Step 3: Convert configuration & check routing configuration on network devices
- Convert configuration as follows vlan, trunking, access, default route, password, hostname, remote ssh, port-channel, vtp, stack wise...
- Change the routing configuration on the main device
- Backup configuration on network devices and rewrite reports
### Step 4: Check the system again
- Check on user devices that services have been accessed
- Check that the services on the server are working again
### Step 5: Make the network cables beautiful and neat
- Reattach and lock the network cable management bars, bundle the network cables, remove the marked number labels, reapply new labels and mark according to the diagram

# Network Infrastructure
## The project marks ports on cables and records descriptions on interface ports
- Step 1: Check how the old tags on the cables are being noted
- Step 2: Check the interface ports on the network device and VLAN
- Step 3: System downtime notifications
- Step 4: Withdraw each port carefully & handle the server area first
- Step 5: Mark with a new label ` Example: ASW1 - ASW2 => P45 To ASW2 P15, conversely P15 To ASW1 P45 `
- Step 6: Note down the description in the configuration on the interface ports of the network devices

# System Administrator 

*This project has been created as part of the 42 curriculum by <mosantos>*


## Description

NetPractice is an introductory networking project designed to build foundational knowledge in computer networking. Through a web-based training interface, this exercise teaches how to configure IP addresses, connect devices through routers, and understand the role of gateways within a network.

The project consists of 10 progressive levels where you configure network topologies by assigning correct IP addresses, subnet masks, and routing tables. Each level increases in complexity, challenging your understanding of how devices communicate within and across networks.

By completing NetPractice, you gain practical experience with core networking concepts including IP addressing schemes, subnetting, routing mechanisms, and the interaction between different network devices.

## Instructions

### Running the Training Interface

1. Clone this repository:
```bash
git clone [repository_url]
cd netpractice
```

2. Launch the training interface:
```bash
./run.sh
```

3. Access the interface through your web browser at the provided local address (typically `http://localhost:8080`)

### Using the Interface

- Complete each level by configuring the network parameters correctly
- Click "Check again" to verify your configuration
- Once a level is validated, export the configuration using the "Get my config" button
- The exported file will be downloaded as `levelX.json`

### Exporting Configurations

After successfully completing each level:
1. Click the "Get my config" button in the training interface
2. Save the `levelX.json` file (where X is the level number from 1 to 10)
3. Place all 10 exported configuration files at the root of this repository

### Submission Requirements

Your repository must contain:
- This `README.md` file
- 10 exported configuration files: `level1.json`, `level2.json`, ..., `level10.json`
- Each file represents a validated solution for its respective level

## Resources

### Networking Concepts Studied

**IP Addressing and Subnetting:**
- IPv4 address structure and classes
- Subnet masks and CIDR notation
- Network and host portions of an IP address
- Calculating usable IP ranges within a subnet
- Private vs public IP addresses

**Network Devices:**
- **Switches:** Layer 2 devices that connect devices within the same network segment
- **Routers:** Layer 3 devices that connect different networks and route traffic between them
- **Interfaces:** Connection points on network devices with assigned IP addresses

**Routing Concepts:**
- Default gateway configuration
- Routing tables and route entries
- Next-hop routing decisions
- Network reachability and connectivity

**OSI Model Layers (relevant to this project):**
- Layer 2 (Data Link): MAC addressing, switching
- Layer 3 (Network): IP addressing, routing
- Layer 4 (Transport): TCP/UDP protocols

**TCP/IP Model:**
- Understanding the Internet Protocol Suite
- How TCP/IP relates to the OSI model
- Packet forwarding and addressing

### Learning Resources

**Video Tutorials:**
- [Redes](https://youtu.be/dp9ynjJamoI?si=Gx58t-GRtYA279ve)

### AI Usage

AI tools were used in this project for the following purposes:
- **Concept clarification:** Understanding complex networking terminology and relationships between concepts
- **Documentation writing:** Structuring and formatting this README.md file
- **Resource curation:** Identifying high-quality learning materials on networking fundamentals

---

**Note:** This project emphasizes practical understanding. Take time to experiment with different configurations and understand why certain setups work while others fail. The goal is not just to pass the levels, but to internalize how networks function.

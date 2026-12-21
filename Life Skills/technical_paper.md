
# **OSI Model (Open Systems Interconnection Model)**

## **Introduction**

OSI stands for **Open Systems Interconnection Model**. It is a conceptual framework that explains how data travels from one device to another over a network. It was developed by the **International Organization for Standardization (ISO)** in **1984**. The model consists of **seven layers**, and each layer is a packet of protocols and performs a specific function during network communication. It helps network engineers and developers understand how data travels between devices.

## **OSI Model Diagram**

![OSI Model](./images/OSI_MODEL.jpeg)

## **Seven Layers of the OSI Model**

The OSI model consists of seven layers. Each layer has different responsibilities in network communication.

### **Layer 7: Application Layer**

The Application Layer is the topmost layer of the OSI model. It provides network services directly to user applications and allows users to access network resources.

**Functions:**

- Provides an interface between users and network services.
- Allows applications to communicate over a network.
- Supports web browsing, email, and file transfers.

**Protocols:**

- HTTP
- HTTPS
- FTP
- SMTP
- DNS

**Example:** When a user opens a website using a browser, the application layer handles the web request using HTTP or HTTPS.

### **Layer 6: Presentation Layer**

The Presentation Layer is responsible for translating and formatting data so that the receiving computer can understand it. It also handles encryption and compression.

**Functions:**

- Converts data into a suitable format.
- Encrypts and decrypts information.
- Compresses and decompresses data.

**Examples:**

- JPEG
- PNG
- ASCII
- GIF

**Example:** When a user accesses a secure website, encryption helps protect information during communication.

### **Layer 5: Session Layer**

The Session Layer establishes, manages, and terminates communication sessions between two devices or applications.

**Functions:**

- Establishes communication sessions.
- Maintains active sessions.
- Terminates sessions after communication.
- Provides synchronization during data exchange.

**Example:** When a user logs into an online application, a communication session is maintained until the user logs out or the session expires.

### **Layer 4: Transport Layer**

The Transport Layer provides end-to-end communication between devices. It divides large amounts of data into smaller segments and manages their delivery.

**Functions:**

- Divides data into smaller segments.
- Provides end-to-end communication.
- Manages flow control.
- Supports error recovery.

**Protocols:**

1. **TCP (Transmission Control Protocol):**
   - Provides reliable data transmission.
   - Uses acknowledgements.
   - Retransmits lost data.

2. **UDP (User Datagram Protocol):**
   - Provides faster data transmission.
   - Does not guarantee delivery.
   - Commonly used in online gaming and live-streaming.

**Example:** TCP is commonly used when downloading files, while UDP can be used for real-time video communication.

### **Layer 3: Network Layer**

The Network Layer is responsible for routing data from the source device to the destination device across different networks.

**Functions:**

- Provides logical addressing using IP addresses.
- Determines the route for data transmission.
- Transfers packets between networks.
- Handles packet forwarding.

**Protocols:**

- IPv4
- IPv6
- ICMP

**Networking Device:** Router.

**Example:** When a computer sends data to another computer on a different network, the network layer uses IP addresses to identify the destination.

### **Layer 2: Data Link Layer**

The Data Link Layer transfers data between directly connected devices on the same network. It converts packets into frames and uses MAC addresses for local communication.

**Functions:**

- Converts packets into frames.
- Uses MAC addresses.
- Detects transmission errors.
- Controls access to the transmission medium.

**Examples:**

- Ethernet
- Wi-Fi
- PPP

**Networking Devices:**

- Network Switch
- Network Interface Card (NIC)

**Example:** When two computers communicate on the same local network, the data link layer uses MAC addresses to help deliver frames to the correct device.

### **Layer 1: Physical Layer**

The Physical Layer is the lowest layer of the OSI model. It transmits raw binary data (0s and 1s) through physical transmission media.

**Functions:**

- Transmits raw bits between devices.
- Defines cables and connectors.
- Specifies signal types.
- Defines data transmission speed.

**Examples:**

- Ethernet cables
- Fiber optic cables
- Radio signals
- RJ45 connectors

**Networking Devices:**

- Hub
- Repeater

**Example:** When two computers are connected using an Ethernet cable, the physical layer transmits data as electrical signals through the cable.

## **Real-World Application**

When a user opens a website in a browser, the OSI model helps explain how communication takes place. The application layer handles the web request, while the transport layer manages data delivery. The network layer determines the destination using IP addresses. The data link and physical layers transmit the information through the network. At the receiving end, the data is processed through the layers until the website content reaches the browser.

## **Importance of the OSI Model**

- Helps understand network communication.
- Makes network troubleshooting easier.
- Provides a standard framework for networking.
- Helps developers understand different network protocols.
- Explains how different networking technologies work together.

## **Conclusion**

The OSI model is an important concept in computer networking. Its seven layers explain how data moves between devices over a network. Understanding the OSI model helps students, developers, and network administrators understand communication processes and solve networking problems efficiently.

## **References**

- [YouTube - OSI Model Explained](https://www.youtube.com/watch?v=vv4y_uOneC0)
- [IBM - What Is the OSI Model?](https://www.ibm.com/think/topics/osi-model)
- [Cloudflare - What Is the OSI Model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [Cisco - The OSI Reference Model](https://www.cisco.com/c/dam/en/us/products/collateral/switches/catalyst-2950-series-switches/prod_white_paper0900aecd8013313e.pdf)



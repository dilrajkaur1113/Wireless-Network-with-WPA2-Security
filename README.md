# Wireless-Network-with-WPA2-Security

Devices Needed:
1) 1 Wireless Router (e.g., Linksys WRT300N)

2) 2–3 Laptops / PCs with Wireless NIC

3) (Optional) 1 Server for DHCP / DNS

Step 1 — Add Wireless Router
1) Open Cisco Packet Tracer
2) Go to Wireless Devices → Wireless Router
3) Drag WRT300N / Linksys Router into the workspace

Step 2 — Configure Wireless Network (SSID)
1) Click the wireless router
2) Go to Config → Wireless
3) Set the following:
    SSID: MyWiFi
    Channel: Auto
    Mode: Mixed

Step 3 — Set WPA2 Security
1) Router → Wireless Security
2) Configure:
    Security Mode: WPA2-PSK
    Encryption: AES
    Passphrase: 12345678

Step 4 — Enable DHCP
1) Router → Setup → Basic Setup
2) Enable DHCP
3) Configure IP pool:
     Start IP: 192.168.1.100
       End IP: 192.168.1.150

Step 5 — Connect PCs to Wi-Fi
1) Select Laptop → Physical Tab
     Insert Wireless NIC
2) Go to Desktop → PC Wireless
3) Connect to SSID: MyWiFi
4) Enter password: 12345678
5) Wait for DHCP to assign IP

Step 6 — Test Connectivity
On laptop → Command Prompt:
    ping 192.168.1.1
If replies → WiFi + WPA2 works successfully  

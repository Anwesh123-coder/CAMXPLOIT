# CAMXPLOIT

Security reconnaissance and assessment tool for identifying potentially exposed IP cameras by analyzing open ports, service configurations, and common misconfigurations.

RTSP Detection & Testing: Actively probes ports for RTSP (not just port 554), detects RTSP on non-standard ports (e.g., 443, 8000)
Service Name Display: Shows service names for each open port (e.g., [OPEN] 8080/tcp HTTP-Alt (Web Interface))
RTSP Credential Testing: Tests RTSP Basic Auth credentials on RTSP ports (prioritized over HTTP)
Smart Brand Detection: Automatically suggests RTSP URLs for known camera brands (Axis, Hikvision, Dahua) even if RTSP not detected
Enhanced Credential Testing: Priority-based testing (most common credentials first), faster timeouts, progress indicators
Expanded Credential Database: 100+ default credentials across multiple camera brands
Better Stream Detection: Clear VLC vs browser guidance, multipart stream detection
Performance Improvements: Automatic port deduplication, better timeout handling, prevents hanging
IP:PORT Format Support: Accept IP:PORT format (e.g., 192.168.1.1:85) to scan specific ports or ensure custom ports are checked
Expanded Port Coverage: Added common alternative ports (81-89, 21-23, 1024-1030, etc.) for better camera detection
# 🚀 Features
✔️ Scans all common CCTV ports
✔️ Detects exposed camera login pages
✔️ Checks if the device is a camera stream
✔️ Identifies camera brands & known vulnerabilities
✔️ Tests for default credentials on login pages
✔️ Provides manual search links (Shodan, Censys, Zoomeye, Google Dorking)
✔️ Google Dorking suggestions for deeper recon
✔️ Enhanced Camera Detection with detailed port analysis and brand identification
✔️ Live Stream Detection for RTSP, RTMP, HTTP, and MMS protocols
✔️ Comprehensive IP & Location Information with Google Maps/Earth links
✔️ Multi-threaded Port Scanning for faster results
✔️ Enhanced Error Handling and SSL support
✔️ Detailed Camera Brand Detection (Hikvision, Dahua, Axis, Sony, Bosch, Samsung, Panasonic, Vivotek, CP Plus)
✔️ ONVIF Protocol Support for standardized camera communication
✔️ Smart Brute-force Protection with rate limiting
✔️ Detailed Port Analysis showing server information and authentication types
✔️ RTSP Detection on Any Port - Actively probes ports for RTSP, not just standard port 554
✔️ Service Name Identification - Shows what service is running on each open port
✔️ RTSP Credential Testing - Tests RTSP Basic Auth (most important for CCTV cameras!)
✔️ Smart RTSP Suggestions - Automatically suggests RTSP URLs for detected camera brands
✔️ Priority Credential Testing - Tests most common credentials first (admin:admin, admin:1234, etc.)
✔️ Expanded Credential Database - 100+ default credentials across all major CCTV brands
✔️ VLC Integration Guide - Clear instructions for viewing RTSP streams in VLC Media Player
✔️ Multipart Stream Detection - Detects MJPEG streams (multipart/x-mixed-replace)
✔️ IP:PORT Format Support - Accept IP:PORT input to scan specific ports or ensure custom ports are checked

# 📚 Supported Brands & Devices
Hikvision, Dahua, Axis, Sony, Bosch, Samsung, Panasonic, Vivotek, CP Plus, and most generic DVR/NVRs
CP Plus DVRs (e.g., CP-UVR-0401E1-IC2) with custom ports
Any device exposing RTSP, HTTP, RTMP, or MMS video streams

Scanning all ports (1000+) may take several minutes, depending on your network and target.
The tool uses multi-threading for port, login, and password checks for speed.
If you see "No camera found" but you know a camera is present, check the open ports and look for custom ports in the output.
For best results, run as administrator/root to avoid local firewall issues.
RTSP ports are prioritized for credential testing (most important for CCTV cameras)
RTSP links are shown prominently - use VLC Media Player to test them
HTTP/HTTPS streams can be opened directly in your web browser
Credential testing has a 2-minute timeout to prevent hanging
Service names help identify what's running on each port
Use IP:PORT format if you know a specific port (e.g., 192.168.1.1:85) - ensures that port is scanned even if not in common ports list
Custom ports are automatically included when using IP:PORT format

# Usage Tips
Enter the public IP address (or IP:PORT format) of the target device when prompted.

Input Formats:

192.168.1.1 - Scans all common CCTV ports
192.168.1.1:85 - Scans all ports + ensures port 85 is checked (useful for custom ports)
192.168.1.1:9000 - Scans all ports + ensures port 9000 is checked
🔍 What It Does:
1️⃣ Scans open ports (Common CCTV ports) with service name identification
2️⃣ Checks if a camera is present
3️⃣ If a camera is found, it:

Searches for login pages
Tests RTSP credentials (prioritized) and HTTP credentials
Identifies camera brand & vulnerabilities
Suggests RTSP URLs for detected brands
Detects live streams (RTSP, RTMP, HTTP, MMS) with viewing instructions
Provides location information with maps
Shows service names and authentication types
4️⃣ Provides manual search URLs for deeper investigation.

# installation 

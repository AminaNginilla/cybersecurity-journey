 NexaCTF 2026 – Th3 P1ckup

Category: Digital Forensics  
Difficulty: Easy  
Tools: Wireshark, Python, bkcrack

 1. Challenge Description

The challenge involved investigating network traffic between a workstation and an internal file-sharing server. Someone had downloaded a file, and the goal was to discover what was inside it.

 2. Investigation

 Step 1: Analyze the network traffic

I opened the provided PCAP file in Wireshark.

I identified:
- Workstation: `10.13.37.5`
- File server: `10.13.37.50`
- Requested file: `backup_data.zip`

 Step 2: Recover the downloaded file

I used Wireshark's HTTP Object Export feature to extract `backup_data.zip` from the network capture.

 Step 3: Inspect the ZIP archive

I used Python to inspect the archive.

I discovered that it contained a file named `qr.png` and that the file was encrypted.

 Step 4: Recover the file

I used bkcrack to recover the ZIP encryption keys.

I then decrypted the image and opened it.

 Step 5: Find the flag

The decrypted image contained a QR code. Scanning the QR code revealed the challenge flag.

 3. Skills Practised

- Network traffic analysis
- HTTP investigation
- File extraction from PCAP captures
- ZIP archive analysis
- Python scripting and file inspection
- ZIP encryption recovery
- QR code analysis

 4. Key Lesson

This challenge taught me how network traffic can reveal downloaded files and how digital forensic tools can help recover and investigate suspicious data.

Status: Solved

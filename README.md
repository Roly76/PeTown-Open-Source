# PeTown-Open-Source
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/et5h9dKZd)
[![GitHub Release](https://img.shields.io/badge/Release-v0.1.0--alpha-blue?style=for-the-badge)](https://github.com/Roly76/PeTown-Open-Source/releases)

Local server emulator and reverse engineering project for the mobile game Pocketown. Features Python-based network protocol decoding (XOR/Protobuf), local HTTP server emulation, and automated packet injection for educational and research purposes.

> **⚠️ DISCLAIMER:** This project is for **educational and reverse engineering research purposes only**. The game is a White Label app that frequently changes its name, IP, and DNS. This tool does not distribute any copyrighted assets, only the logic to emulate the server. The author is not responsible for any misuse or violation of the game's Terms of Service.

## 🚀 Getting Started (How to Run)

To run the local server, you will need to set up the environment and configure your network. Follow these steps carefully.

### Prerequisites

1.  **Python 3.8+:** [Download here](https://www.python.org/downloads/). Make sure to check "Add Python to PATH" during installation.
2.  **The Game Client:** You need the APK (v5.0.3) installed on an Android device (iOS not tested).
3.  **Assets & Tools:** Download the required files from our Google Drive (see below).
4.  **Network:** Both your PC and your Android device must be connected to the **same Wi-Fi network**.
5.  **USB Debugging:** Developer Mode and USB Debugging must be enabled on your Android device.

### Step 1: Download the Assets

You have two options to get the required files:

**Option A (Easiest & Recommended):** Download the Release Bundle
1. Go to the **[Releases page](https://github.com/Roly76/PeTown-Open-Source/releases)** of this repository.
2. Download the latest `.zip` file (e.g., `Stub.zip`).
3. Extract the contents into a folder on your PC. This folder already contains everything you need to run the server.

**Option B: Download from Google Drive (For Developers & Full Archive)**
Due to GitHub file size limits, the raw files and the development archive are hosted on Google Drive:
👉 **[Download Assets (Google Drive)](https://drive.google.com/drive/folders/14rbLty2H7JhDksgeS26qXWnkigfixlk?usp=drive_link)**

Inside the Google Drive folder, you will find:
*   📂 **`Setup/`**: If you prefer to download the files manually instead of the `.zip` release.
*   📂 **`01_Collection_Development/`**: The project's research archive. You do **not** need this to play.

### Step 2: PC Configuration

1.  **Find your PC's Local IP:** Open CMD and type `ipconfig`. Look for the IPv4 address of your Wi-Fi adapter (e.g., `192.168.1.104`).
2.  **Edit the .bat files:** Open the following files in a text editor (Notepad++ or VSCode) and change the IP `192.168.1.104` to your PC's IP:
    *   `Setup/rodar_v536_cena.bat`
    *   `Setup/iniciar_dns.bat`
    *   `Setup/dns_server.py`
3.  **Edit the Stub file:** Open `Setup/stub_v536.py` and update the IP in the same way.
4.  **Run the DNS Server:** Double-click `Setup/iniciar_dns.bat`. A terminal window will open. If successful, it will display a message like `DNS desviado` along with the addresses.
5.  **Run the Game Server:** Double-click `Setup/rodar_v536_cena.bat`. Wait for the message: `STUB POCKETOWN v5.36 ligado em ...`.

### Step 3: Android Configuration

1.  **Change Wi-Fi Settings:** Go to your Wi-Fi settings, tap on the connected network, and change from **DHCP** to **Static**.
2.  **Set DNS:** In the "DNS 1" field, enter your PC's local IP (e.g., `192.168.1.104`).
3.  **Connect via USB:** Connect your Android device to the PC via USB (ensure USB Debugging is active).
4.  **Open the Game:** Launch PeTown on your device. It should automatically connect to your local server.

---

## 🔬 Reverse Engineering & Protocol Analysis (For Developers)

This project is the result of extensive reverse engineering of the game's network protocol. To help other developers understand the architecture, we provide the tools and data used to map the protocol.

### How the Protocol Works

1.  **HTTP Transport:** The game communicates via HTTP POST requests to the server.
2.  **Frame Structure:**
    *   `Size` (4 bytes, Big-Endian)
    *   `Code` (1 byte)
    *   `Command` (4 bytes, Big-Endian)
    *   `Body` (Encrypted payload)
3.  **Encryption:** The payload is encrypted using a cyclic XOR key. The key is derived by XORing the session ID (sent by the client) with a static constant (`nrutas`).

### Analysis Tools

We have included the scripts used to parse PCAP files and extract the commands in the `01_Collection_Development/` folder. The raw `.pcap` and `.pcapng` files used for this analysis are available on Google Drive:
👉 **[Download Assets (Google Drive)](https://drive.google.com/drive/folders/1N3vSEkhESJwsMbSeuVYuB2qLxDiw6ALj?usp=drive_link)**

### Current State (Pre-Alpha)

The project is currently in a **Pre-Alpha** state. The following features are working:
*   Hub exploration.
*   Pokémon battles in the grass.
*   Catching Pokémon.
*   Buying items in the shop.

**Known Issues:** Some features from previous versions need to be reviewed and fixed due to adjustments made for new features. Many functions are still a work in progress.

### Credits & Tools

This project would not be possible without the following tools:
*   **[Il2CppDumper](https://github.com/Perfare/Il2CppDumper)** by Perfare (Used to extract the game's metadata and class structures).
*   **[Scapy](https://scapy.net/)** (Used in early packet analysis).

## 🚧 Current State & Known Issues (Pre-Alpha)

**Important:** This project is in a very early stage of development (Pre-Alpha). The goal is to map and emulate all the HUD functions of the game. 

If you are testing the server, please be aware that **the following features are currently BUGGY or NOT IMPLEMENTED**. Do not worry, **this is not an installation error on your part**, but rather a limitation of the current server code that is still being reverse-engineered.

### ✅ What is currently working (Playable)
*   Hub exploration.
*   Pokémon battles in the grass.
*   Some store purchases.
*   Inventory (Bag) interactions.

### 🐛 Known Issues (What to expect)

**Pokemon Tab:**
*   **Follow Icon:** The icon to make a Pokémon follow you is missing.
*   **Moves/Stars/IVs:** Changing moves, upgrading stars, or changing IVs shows the action, but the server does not save the real stats.
*   **Awaken (Ranks):** Awaken consumes the Pokémon, but does not grant XP or level up the Rank (R0 to R6). The evolution system is incomplete.
*   **EVs & Candies:** Interacting with EVs or using Candies to level up causes the UI to freeze. The level updates on the screen but does not save to the server state.
*   **Names:** Pokémon appear with generic names instead of their Pokédex names.

**Research Tab:**
*   **Synthesis:** Pokémon synthesis does not work.
*   **Names:** Same issue with generic Pokémon names.

**Capsule Tab:**
*   **Capsule Points:** Capsule points do not drop after battles/actions.
*   **Obtained Pokémon:** Pokémon obtained via Capsule do not appear in the Box or Party.

---
*(The Reverse Engineering section follows below)*

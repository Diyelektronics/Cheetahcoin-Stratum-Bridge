# Windows Installation Guide

DIY EleKtronics Cheetahcoin Stratum Bridge
Version 1.0.0-beta

## 1. Install Python

Download Python from:

https://www.python.org/downloads/

During installation, select Add Python to PATH.

Open PowerShell and verify:

    python --version

Python 3.10 or newer is recommended.
Development testing used Python 3.12.

## 2. Install Cheetahcoin Core

Download Cheetahcoin Core from a trusted project source.

Start the wallet and allow the blockchain to
synchronize completely.

Back up your wallet before proceeding.

## 3. Configure Cheetahcoin Core

Close Cheetahcoin Core.

The default Windows configuration directory is:

    %APPDATA%\Cheetahcoin

Create or edit cheetahcoin.conf in the active
data directory.

Add the following settings, avoiding duplicate
or conflicting entries:

    server=1
    rpcbind=127.0.0.1
    rpcallowip=127.0.0.1
    rpcport=8536
    rpcuser=YOUR_RPC_USERNAME
    rpcpassword=YOUR_STRONG_RPC_PASSWORD

Replace the username and password with your own.

Restart Cheetahcoin Core.

## 4. Verify Your Node

Open the Cheetahcoin Core RPC console.

Enter:

    getblockchaininfo

Verify that your blockchain is synchronized.

Then enter:

    getmininginfo

Verify that the node reports mining information.

## 5. Create a Mining Address

Create a receiving address in your Cheetahcoin wallet.

This address will receive your solo mining rewards.

## 6. Download the Stratum Bridge

Visit:

https://github.com/Diyelektronics/Cheetahcoin-Stratum-Bridge

Select Code, then Download ZIP.

Extract the ZIP file to a folder of your choice.

Open PowerShell in the extracted project folder.

## 7. Configure the Stratum Bridge

Run:

    Copy-Item pool.conf.example pool.conf
    notepad pool.conf

Configure the following settings:

    url: 127.0.0.1:8536
    auth: Your RPC username
    pass: Your RPC password
    btcaddress: Your Cheetahcoin receiving address
    donation: 0.0

The btcaddress field is inherited from the original
Bitcoin project. Enter a Cheetahcoin address here.

Find your computer's local IPv4 address by running:

    ipconfig

Change serverurl to your computer's local IP address.

Example:

    "serverurl": ["192.168.1.100:3333"]

Replace the example IP address with your actual IP.

Save and close the configuration file.

## 8. Configure Windows Firewall

Open PowerShell as Administrator.

Example firewall rule:

    New-NetFirewallRule -DisplayName "Cheetahcoin Stratum" -Direction Inbound -Protocol TCP -LocalPort 3333 -RemoteAddress 192.168.1.101 -Action Allow

Replace 192.168.1.101 with your miner's IP address.

Add separate rules for additional authorized miners.

Do not disable Windows Firewall.

Do not expose ports 3333 or 8536 to the internet.

## 9. Start the Stratum Bridge

From the project directory, run:

    python stratum_server.py pool.conf

Keep the PowerShell window open while mining.

Cheetahcoin Core must also remain running.

## 10. Configure Your Miner

Example miner settings:

    Pool: stratum+tcp://192.168.1.100:3333
    Username: Your Cheetahcoin receiving address
    Password: x

Replace the example IP address with the bridge
computer's actual IP address.

Some miners require the hostname and port to be
entered separately.

The bridge uses the payout address in pool.conf.
The miner username does not control the payout.

Miner passwords are not enforced.

## 11. Verify Mining

Watch the Stratum Bridge console for:

- Successful RPC communication
- New mining jobs
- Miner connections
- Accepted shares
- Block submission messages

Accepted shares do not necessarily mean that
a valid blockchain block has been discovered.

Mining logs are stored in:

    logs\stratum.log

## 12. Stop Mining

Press CTRL+C in the Stratum Bridge PowerShell window.

You may leave Cheetahcoin Core running.

## Step 13 - Restarting the Stratum Bridge After a Computer Shutdown

If your computer has been shut down, restarted, or experienced a power outage, you do not need to reinstall the Stratum Bridge or repeat the installation process.

Your existing configuration settings are saved in the `pool.conf` file.

### Step 1 - Start Cheetahcoin Core

1. Open Cheetahcoin Core using your normal startup method.
2. Allow the wallet to finish loading.
3. Wait until the blockchain is fully synchronized.

Cheetahcoin Core must be running and synchronized before starting the Stratum Bridge.

### Step 2 - Open the Stratum Bridge Folder

1. Open Windows File Explorer.
2. Navigate to your Cheetahcoin Stratum Bridge installation folder.
3. Verify that the folder contains `stratum_server.py` and `pool.conf`.
4. Click inside the File Explorer address bar at the top of the window.
5. Type:

   ```
   powershell
   ```

6. Press Enter.

A PowerShell window will open directly inside your Stratum Bridge folder.

### Step 3 - Start the Stratum Bridge

Enter the following command in PowerShell:

```powershell
python stratum_server.py pool.conf
```

Press Enter.

The Stratum Bridge should connect to Cheetahcoin Core, generate a mining job, and begin listening for incoming miner connections.

### Step 4 - Verify Your Miners Are Connected

Your miners should automatically reconnect if their pool settings have not changed.

Watch for the following messages in the PowerShell window:

- `Stratum listening`
- `connected`
- `New job`
- `share ok`

These messages indicate that the bridge is running and accepting mining shares.

> **IMPORTANT:** Keep both the Stratum Bridge PowerShell window and Cheetahcoin Core running while mining.

### Safely Shutting Down

1. Click inside the Stratum Bridge PowerShell window.
2. Press `Ctrl+C` to stop the Stratum Bridge.
3. Close Cheetahcoin Core normally.
4. Wait for Cheetahcoin Core to finish shutting down.
5. Shut down your computer.

### Additional Notes

- You do not need to reinstall Python, Git, or the Stratum Bridge after restarting your computer.
- You do not need to download the blockchain again.
- Your existing configuration settings are retained.
- If your computer's local IP address changes, update the `serverurl` setting in `pool.conf` and your miners' pool settings as necessary.
- If you move your installation to another computer, verify your RPC configuration, local IP address, and Windows Firewall rules.

---

**DIY EleKtronics - Happy Mining!**

## Need Help?

Visit ChatGPT:

https://chatgpt.com/

Provide the GitHub repository URL and ask:

Help me install the DIY EleKtronics Cheetahcoin
Stratum Bridge on Windows. Guide me one step at
a time and wait for my results after each step.

Never share your actual RPC password, private keys
or wallet recovery phrase.

## Support DIY EleKtronics

YouTube:
https://www.youtube.com/@DIYELEKTRONICKITS

GitHub:
https://github.com/Diyelektronics

Ko-fi:
https://ko-fi.com/diyelektronics

DIY Camera Help Blog:
https://diycamerahelp.blogspot.com/

## Acknowledgments

Original Bitcoin Stratum Pool developer:
davide3011

Cheetahcoin adaptation and testing:
DIY EleKtronics

Development assistance and documentation:
ChatGPT by OpenAI

Released under the MIT License.

Happy Mining!

# DIY EleKtronics Cheetahcoin Stratum Bridge

## Your Miners. Your Node. Your Rewards.

A lightweight, open-source Python Stratum V1 bridge
adapted for Cheetahcoin solo mining.

Connect compatible cryptocurrency miners directly to
your own Cheetahcoin Core node without relying on an
external mining pool.

**Release: v1.0.0-beta**

## Features

- Private solo mining
- No mandatory developer mining fees
- No registration required
- No external mining pool required
- Stratum V1 protocol
- SHA256d mining
- Automatic block submission
- Server-side share validation
- Variable difficulty support
- Version rolling support
- Local console and file logging
- No third-party Python runtime dependencies
- Free AI-assisted installation guidance

## Target Mining Hardware

- ESP32-based SHA256d miners
- DIY EleKtronics Miner
- NerdMiner
- Bitaxe ASIC miners
- Other compatible Stratum V1 SHA256d miners

Compatibility may vary by firmware and hardware.

## How It Works

    ESP32 / NerdMiner / Bitaxe
                |
                v
       Stratum Bridge :3333
                |
                v
       Cheetahcoin Core :8536
                |
                v
       Cheetahcoin Blockchain

The bridge obtains mining jobs from your local
Cheetahcoin Core node, distributes work to your
miners, validates submitted shares and submits
potential blocks to the blockchain.

## Requirements

- Windows PC
- Python 3.10 or newer
- Fully synchronized Cheetahcoin Core node
- Cheetahcoin receiving address
- Compatible SHA256d mining hardware
- Local network connection

Development testing was performed using Python 3.12
on Windows. Other environments may require adjustments.

## Quick Start

1. Install Python.
2. Install and synchronize Cheetahcoin Core.
3. Enable local RPC communication.
4. Download this repository.
5. Copy pool.conf.example to pool.conf.
6. Configure your RPC credentials and payout address.
7. Configure your local Stratum listening address.
8. Start the bridge.
9. Connect your mining hardware.

Start the bridge using:

    python stratum_server.py pool.conf

Default Cheetahcoin RPC port: 8536

Default Stratum mining port: 3333

Detailed installation instructions will be included
in INSTALL-WINDOWS.md.

## Mining Rewards

Mining rewards are directed to the payout address
configured in pool.conf.

The donation setting defaults to zero.

This project does not require mandatory developer
mining fees or paid subscriptions.

Accepted shares do not necessarily represent valid
network blocks or earned cryptocurrency.

Solo mining rewards are not guaranteed.

## Security

This software is intended for private local network
use only.

- Never expose RPC port 8536 to the internet.
- Never forward Stratum port 3333 to the internet.
- Restrict firewall access to authorized miners.
- Miner passwords are not enforced by the bridge.
- Never publish your private pool.conf file.
- Never share wallet private keys or recovery phrases.
- Keep your wallet backed up.
- Use strong and unique RPC credentials.

## AI-Assisted Installation and Support

This project was adapted for Cheetahcoin by
DIY EleKtronics in collaboration with ChatGPT.

Need help installing or troubleshooting the bridge?

Visit:

https://chatgpt.com/

Provide the URL of this GitHub repository and ask:

> Help me install the DIY EleKtronics Cheetahcoin
> Stratum Bridge. Guide me one step at a time,
> including installing Python, configuring my
> Cheetahcoin Core node, setting up the bridge,
> configuring my firewall and connecting my miners.

Never provide ChatGPT with your private keys,
wallet recovery phrases or actual RPC passwords.

AI assistance is not a guarantee of technical
support or correct operation.

## Acknowledgments

### Original Developer

Special thanks to davide3011, the original developer
of the Bitcoin Stratum Pool (v1) project on which
this Cheetahcoin adaptation is based.

https://github.com/davide3011/startum-server

The original MIT license and copyright notice
have been retained.

### Cheetahcoin Adaptation

DIY EleKtronics

- Cheetahcoin integration
- Hardware testing
- Configuration development
- Real-world mining experiments
- Community education

### AI Development Assistance

ChatGPT by OpenAI

- Software adaptation assistance
- Troubleshooting
- Configuration assistance
- Technical documentation
- Installation guidance

https://chatgpt.com/

### Additional Acknowledgments

- Cheetahcoin Core developers
- Bitcoin Core developers
- NerdMiner developers
- Bitaxe developers
- Python developers
- The open-source community
- DIY EleKtronics subscribers and supporters

## Follow DIY EleKtronics

YouTube:
https://www.youtube.com/@DIYELEKTRONICKITS

GitHub:
https://github.com/Diyelektronics

Ko-fi Shop:
https://ko-fi.com/diyelektronics

DIY Camera Help Blog:
https://diycamerahelp.blogspot.com/

## Buy Me a Coffee

If this project helped you build your own private
solo mining pool, please consider buying me a coffee.

Your support helps fund future open-source projects,
hardware experiments and educational videos.

https://ko-fi.com/diyelektronics

Donations are completely voluntary.

## Current Limitations

- Experimental beta software
- Intended for private solo mining
- No individual miner payout accounting
- No enforced miner password authentication
- No production-grade public pool security
- Limited hardware and operating system testing
- Block acceptance depends on network consensus rules

## License

Released under the MIT License.

Original copyright (c) 2026 davide3011.

See LICENSE for the complete license terms.

## Disclaimer

This software is provided as-is without warranty.

Cryptocurrency mining involves risks, including
electricity costs, hardware failure, rejected blocks
and potential financial loss.

Use this software at your own risk.

This is an independent community project and is
not an official Cheetahcoin or OpenAI product.

---

Developed for the mining community by DIY EleKtronics
with assistance from ChatGPT.

Happy Mining!

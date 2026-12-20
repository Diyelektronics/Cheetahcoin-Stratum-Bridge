# Troubleshooting Guide

DIY EleKtronics Cheetahcoin Stratum Bridge
Version 1.0.0-beta

## GBT Poll Error

Example:

    GBT poll error: Expecting value: line 1 column 1

Possible causes:

- Cheetahcoin Core is not running.
- Incorrect RPC username or password.
- Incorrect RPC port.
- Incorrect active blockchain data directory.
- RPC server is not enabled.

Verify that Cheetahcoin Core is running and that
the RPC credentials in both configuration files match.

Default RPC port: 8536

## Blockchain Not Synchronized

Open the Cheetahcoin Core RPC console and enter:

    getblockchaininfo

Allow the blockchain to synchronize completely
before attempting to mine.

## Windows Error 10013 or 10048

The Stratum port may be occupied or reserved.

Open PowerShell and enter:

    netstat -ano | findstr :3333

Check for existing Windows port forwarding rules:

    netsh interface portproxy show all

Identify the conflicting service before making
any changes.

Alternatively, select another available Stratum
port in pool.conf and update your miner settings.

## Miner Cannot Connect

Check the following:

- Stratum Bridge is running.
- Correct computer IP address.
- Correct Stratum port.
- Windows Firewall permits the miner IP address.
- Miner and computer can communicate.
- Guest network isolation is not blocking access.

Do not disable your firewall or expose the
Stratum server to the public internet.

## Miner Connected But Not Hashing

Check for:

- New mining jobs in the console.
- RPC communication errors.
- Unsupported mining firmware.
- Incorrect mining algorithm.
- Miner overheating.
- Unstable Wi-Fi connection.

Cheetahcoin requires compatible SHA256d mining.

## No Accepted Shares

The default starting share difficulty is 512.

Small ESP32 miners may take considerable time
to submit a share at this difficulty.

For low-hashrate miners, experiment with:

    "mindiff": 1,
    "startdiff": 1,

Restart the bridge after changing its configuration.

Share difficulty does not change the blockchain
network difficulty or the probability of finding
a valid network block.

## Accepted Shares But No Rewards

This is normal during solo mining.

Accepted shares confirm that the miner has
submitted work meeting the pool share difficulty.

A cryptocurrency reward requires a valid block
meeting the blockchain network difficulty and
all applicable consensus rules.

## Orphaned Blocks

A discovered block may become orphaned if it
does not remain on the accepted blockchain.

Orphaned blocks do not provide spendable rewards.

Check your blockchain synchronization and
network connectivity.

## Wallet Balance Not Updating

In the Cheetahcoin Core RPC console, enter:

    getbalance
    getwalletinfo
    listtransactions "*" 10

Newly mined rewards may require additional
confirmations before becoming spendable.

Verify that the payout address in pool.conf
belongs to the intended wallet.

## Windows Restarted Overnight

Windows updates or power management settings
may interrupt mining.

Review Windows Update active hours, sleep
settings and external drive power management.

Do not permanently disable security updates.

## Viewing Stratum Logs

From the project folder, enter:

    Get-Content ".\logs\stratum.log" -Tail 30

To monitor the log continuously:

    Get-Content ".\logs\stratum.log" -Tail 20 -Wait

Press CTRL+C to stop monitoring.

## Python Errors

Verify Python is installed:

    python --version

This project uses the Python standard library
and does not require additional runtime packages.

## Still Need Help?

Visit:

https://chatgpt.com/

Provide the GitHub repository URL and describe
your problem.

Example prompt:

Help me troubleshoot the DIY EleKtronics
Cheetahcoin Stratum Bridge. Walk me through
the troubleshooting process one step at a time.

Include relevant error messages but remove
passwords and other sensitive information.

Never share:

- RPC passwords
- Wallet private keys
- Wallet recovery phrases
- Private configuration files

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

Original developer: davide3011
Cheetahcoin adaptation: DIY EleKtronics
AI development assistance: ChatGPT by OpenAI

Happy Mining!

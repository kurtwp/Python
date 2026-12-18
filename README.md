# Python Scripts

Python tools for network and VoIP work. A few of them are rewrites of my older Perl and Bash scripts, so you can compare how the same job looks in each language.

## What's here

| Script | What it does |
|---|---|
| `SNMPWalk.py` | Walks the SNMP tree of a router, switch or other device and prints what it finds. It supports SNMP v1 and v2c, single GETs and three output styles. See `Snmpwalk readme` for examples. |
| `searchDID.py` | Asks for a phone number and searches every `.pcap` file in the folder for SIP traffic that mentions it. A Python version of the Bash `searchDID.sh`. |
| `findClass.py` | A tidier version of `searchDID.py`, with better error handling. |
| `createRates1.py`, `createRates2.py` | Build a test rate deck with random rates from a list of 6-digit numbers. Python versions of the Perl `create_rates.pl`. |

## Before you start

- Python 3 is required.
- `SNMPWalk.py` needs the pysnmp library: `pip install pysnmp`
- The packet-capture scripts need **tshark**, the command-line version of Wireshark. On Ubuntu or Debian: `sudo apt install tshark`.

## How to run one

```
python3 SNMPWalk.py -t 192.168.1.1 -c public
```

Swap in your device's IP address and SNMP community string. Run any script with `--help`, where offered, to see its options.

Only scan devices you own or have permission to scan.

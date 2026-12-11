# port-scanner
A simple Python port scanner

A simple TCP port scanner written in Python, built to practice networking and socket programming.

## What it does
Scans ports 1-1024 on a given host and prints which ones are open.

## Requirements
- Python 3

## Usage
```bash
python scanner.py
```
By default it scans `127.0.0.1` (your own machine). Change the `host` variable in `scanner.py` to scan another target.

## What I learned
- How TCP connections work
- Using Python's `socket` module
- How to handle timeouts

## Disclaimer
For educational purposes only. Only scan machines you own or have permission to test.
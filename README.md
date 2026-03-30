# Log Scanner Script

This Bash script scans log files in a specified directory for critical errors (`FATAL_ERROR`) and identifies the first file containing such an error.

## Features

- Scans all `.log` files in a directory (`/var/log/my-app` by default).
- Stops scanning after finding the first file with a fatal error.
- Prints the name of the first corrupted log file, if any.

## Prerequisites

- Linux environment
- Bash shell
- Access to the log directory (default: `/var/log/my-app`)



# Configuration
## Overview
config.py is centralized storage of constants and configurable data that is used across other modules.

## What store and what not to store
### To Store:
* Constants
* Data that is intended to change
* Global values that used in more than 1 module.

### Do not Store:
* Data used in only 1 class/module (local variables)
* Data that is intended to be changed automatically by program
* Any other data that is not related to configuration.

## Note
Data in config is **readonly** and can be **only changed manually**.

# Proxy Manager

## Table of Contents
- [Overview](#overview)
- [Dependencies](#dependencies)
- [Configuration](#config)
- [Class: `Manager`](#class-manager)
  - [Constructor](#constructor)
  - [Parameters](#parameters)
  - [Methods](#methods)
- [Usage](#usage)
- [Notes](#notes)

## Overview
The proxy_manager.py module is designed to manage a pool of HTTP proxies for use in web scraping or other activities that require rotating proxies. It handles the retrieval of proxies, validation of their usability, and management of proxy usage limits.

## Dependencies
This module requires the following Python packages:

- `requests`
- `tqdm`
- `json` (part of Python standard library)
- `random` (part of Python standard library)

## Config
_Global configuration module `config.py`_
- `config.PROXYSCRAPE_API_URL`: URL for the proxy API service used to fetch proxy candidates.
- `config.PROXY_TEST_URL`: URL used for testing the validity of the proxies.

## Class: `Manager`
### Constructor
```python 
Manager(proxypool_path: str, max_requests_per_proxy: int, update_threshold=10) -> None
```

### Parameters
* `proxypool_path (str)`: Path to the JSON file where the proxy pool is stored.
* `max_requests_per_proxy (int)`: Maximum number of requests allowed per proxy.
* `update_threshold (int)`: Number of requests before updating the pool (default is 10).

### Methods
* `_get_root_proxy() -> None`
Retrieves the root proxy to use for API requests and sets it for future requests.

* `update_pool() -> None`
Updates the proxy pool by:

* * Removing overused or invalid proxies.
* * Fetching new proxy candidates if the pool is insufficient.
* * Validating new candidates and updating the pool.

* `request_proxy() -> dict`
Returns a usable proxy from the pool, ensuring it meets validity criteria. Updates the pool if necessary.

* `_get_random_proxy() -> dict`
Selects a random usable proxy from the pool.

* `_format_proxy(proxy: dict) -> dict`
Formats a proxy address for use in requests.

* `_fetch_candidates() -> None`
Fetches new proxy candidates from the proxy API service and stores them in the candidates list.

* `_load_pool() -> None`
Loads the proxy pool from the JSON file specified in proxypool_path. Initializes an empty pool if the file is unreadable.

* `_check_proxy_validity(address: str) -> bool`
Checks if a proxy is valid by making test requests to variables.PROXY_TEST_URL. Returns True if the proxy is valid, otherwise False.

* `_save_pool() -> None`
Saves the current proxy pool to the JSON file specified in proxypool_path.

## Usage
Here's a basic example of how to use the Manager class:

```python
import variables
from proxy_manager import Manager

# Initialize the proxy manager
proxy_manager = Manager(proxypool_path='path/to/proxypool.json', max_requests_per_proxy=100)

# Request a proxy
proxy = proxy_manager.request_proxy()
print("Using proxy:", proxy)

# Make a request using the obtained proxy
response = requests.get('http://example.com', proxies=proxy)
print(response.text)
```

## Notes
The proxy servers used in this module might occasionally get blocked or become inactive.
Ensure the paths and API URLs in variables are correctly set up for your environment.
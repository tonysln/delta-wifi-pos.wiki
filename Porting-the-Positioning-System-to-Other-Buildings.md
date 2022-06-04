## Required Data

* Accurate floor maps of the building
* List of all routers in the building (with unique MAC addresses and names to identify)


## Setting Up Maps

1. Get high-quality and detailed floor maps of the building, with constant sizing for each floor.
2. Save the maps as PNG files in the `map` folder as `korrus-1.png` up to `korrus-N.png` for N floors.
3. Create clean versions of the maps (much less detailed for easier viewing) and save them in the same folder as `korrus-N-c.png`. Make sure that otherwise the maps match up with the original ones perfectly.

## Creating Routers Database

Gather information about all routers in the building, specifically the MAC addresses, frequency (2.4 vs 5 GHz), location, SSID value.

All networks must be saved into a CSV file in the `data` folder, following this format:

`x, y, mac, ssid, floor, frequency, name`

## App Configuration

The `config.json` file contains multiple parameters that must be changed for each building, such as:

* Minimum and maximum floor numbers
* Threshold variables
* UI and routers database file paths
* Floor map width and height values in pixels

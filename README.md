# Zabbix Configuration Exporter Tool
---
The `Zabbix Configuration Exporter Tool` is a command-line utility designed to export various configurations from a Zabbix server.

### How it works

1. **Prompt for details**: The tool prompts the user to enter the Zabbix IP, authentication method, and credentials.
2. **Export choice**: Users select what type of configuration they want to export.
3. **Specify directory and format**: Users specify the directory where the exports will be saved and choose the export format.
4. **Export process**: The tool connects to the Zabbix API, retrieves the selected configurations, and exports them to the specified directory. A progress bar shows the export progress.

### Requirements
- Python 3.6 or higher
- `pyzabbix` library
- `rich` library

### Installation
To install the necessary libraries, run:
```bash
pip3 install pyzabbix rich
```

### Usage
To run the tool, execute:
```bash
python3 main.py
```

### Example export

Run `python3 main.py`, select a host export, choose JSON and set the destination to `./exports`. For a fictional host named `web-lab` with ID `10501`, the expected path is `./exports/10501_web-lab.json`.

[configurationExport.py](configurationExport.py) combines the object ID, sanitized name and selected extension. Check the exported file against the source object before using it in another environment. Keep exports containing environment details out of version control.

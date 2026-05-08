# HANA Forecasting Notebook

This project contains a Jupyter notebook for loading HANA data and forecasting heating oil prices.

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Set your HANA credentials before running `main.ipynb`:

```powershell
$env:HANA_ADDRESS="hxehost"
$env:HANA_PORT="39013"
$env:HANA_USER="your_hana_user"
$env:HANA_PASSWORD="your_hana_password"
$env:HANA_ENCRYPT="false"
```


# 🛠️ Bill of Materials Updater Script 📦

## Overview
This script automates the process of updating all available Bill of Materials (BOMs) in Rackbeat. More specific what _this_ updater does compared to others, is doing a regular product update, but first after it stores all the product/BOM-number in a CSV file, and then for each of those, update the BOM to make sure that the `Adjust negative to 0` option is set as true, for all. 

```bash
  pip install -r requirements.txt
```

## How to Run

Insert your bearer token in the script:
```
'Authorization': f'Bearer {BEARER_TOKEN}',
``` 
Execute the script:
```
python bulk-set-bom-to-adjust-negative-lines-to-0.py 
```
## Script Workflow
Get All BOMs: The script fetches a list of all BOMs and writes their product numbers to a CSV file named boms.csv.

Set Adjust Negative Lines to 0: It iterates through the CSV file, setting the "Adjust negative lines to 0" checkmark for each BOM.

Print Results: The script prints the results, indicating success with a checkmark (✅) or displaying errors (❌) for unsuccessful updates.

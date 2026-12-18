## Track Calories and Weight
### TCAW 3.0 and 6 support lib shortcuts. 7 Shortcuts that make one "app".

3.0.0 - 2026-12-18
Added
- Scan barcode to load food info from https://world.openfoodfacts.org
- Food Query stores json from get request to Files > TCAW 3.0 >
  - cache > barcode.json
  - food > food.json
- Choose from previously scanned food when adding to daily log
Changed
- New Submenu
Removed
- Calories and macros individual input

### [TCAW 3.0](https://www.icloud.com/shortcuts/7f19e48726914f93beb6c1bb1da10a90)

### [TCAW 3.0 Submenu lib](https://www.icloud.com/shortcuts/9d7be415a614474cbbbdd86a8c9cb674)

### [TCAW 3.0 Food lib](https://www.icloud.com/shortcuts/3d4cbb98aa414bee9f6be43f84c9ad33)

### [TCAW 3.0 Scan Barcode lib](https://www.icloud.com/shortcuts/d5be6779024d4243b283fbb7bfbc4077)

### [TCAW 3.0 Food Query lib](https://www.icloud.com/shortcuts/bd58b8954aac431c8dd12d0efdb2ad27)

### [TCAW 3.0 Storage lib](https://www.icloud.com/shortcuts/b07bdbdc05ae4d89bbdf38c56042200b)

### [TCAW 3.0 Average Calories lib](https://www.icloud.com/shortcuts/f64a81b9bb6742ee993a7e456ed802e8)




Version 2.1.2 - 2026-12-14

- Added Food input
- Added toggle to hide/show main menu icons
- Food input now saves to food.json instead of data.csv
- Sanitize food input in submenu shortcut

Version 2.11 Dec 12, 2026

- Added Macros input

Version 2.1 Dec 10, 2026

- Added dynamic item creation for main menu

What this means:
  - Can now add new metric to track by adding entry to `Main Menu Dictionary`

Minor modifications:
- Added confirmation sound when metadata is stored to file
- Added support shortcuts dictionary
- Added Get Text from input under menu selected item

### [TCAW 2.0](https://www.icloud.com/shortcuts/b720a39efccf483db733ff89eef6a9bc)
- Main shortcut
### [Sub menu lib](https://www.icloud.com/shortcuts/24450536988247bab00d169646e71f7c)
*required
- Run by TCAW 2.0 for submenu
### [Storage lib](https://www.icloud.com/shortcuts/52bfbba358cf4d4e8ecde64b192a2ee7)
*required
- Target this shortcut using a daily automation to automatically save inputs to data.csv
- Not directly run from TCAW 2.0
### [Average calories lib](https://www.icloud.com/shortcuts/6bf1e0df19f2497ba2d72a181bda9aa7)
*required
- Run by Storage lib for averaging calories from data.csv
### [Weekly report](https://www.icloud.com/shortcuts/ff5b5d3a9b214fa8af97f210cfc3a9c3)
*optional
- Optional for moving last input in data.csv to a Numbers file.

*required: TCAW 2.0 will not fully function as expected.

*optional: Numbers file will have to be manually created to use. Not run by other shortcuts.

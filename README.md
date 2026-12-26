## Track Calories and Weight
### TCAW 3.0 and 5 support lib shortcuts. 6 Shortcuts that make one "app".
Scan/manual enter barcodes to save food info from https://world.openfoodfacts.org

## 3.0.3 - 2026-12-23
### Added
- Add food by typing barcode; helpful for fruits and vegetables
- Add new serving types for serving size in Options menu ex. tsp, tbsp, cup, can etc.

### [TCAW 3.0](https://www.icloud.com/shortcuts/15086b11f96544fc9e23c236f5f5e68f)

### [TCAW 3.0 Submenu lib](https://www.icloud.com/shortcuts/7d38031197524667b5c5fa5ce80452d5)

### [TCAW 3.0 Food Lib](https://www.icloud.com/shortcuts/04c94145e6944b93919ab44521380996)

### [TCAW 3.0 Food Query lib](https://www.icloud.com/shortcuts/ce981557ca2f42ae95d3479b6e2455c8)

### [TCAW 3.0 Storage lib](https://www.icloud.com/shortcuts/93b607b80a7f4eddaa201c53d56f93e3)

### [TCAW 3.0 Average Calories lib](https://www.icloud.com/shortcuts/ace9074a02894ea7a5a62bd5a4e2e6ad)
---
## 3.0.2 - 2026-12-20
### Added
- Custom food creation
- Edit serving size and calories when scanning food
### Changed
- Choose From food also includes custom foods
- Storage lib saving food log to dictionary json file instead of appending to txt file

### [TCAW 3.0](https://www.icloud.com/shortcuts/a08498402049496f9f9014a9afa789cf)

### [TCAW 3.0 Submenu lib](https://www.icloud.com/shortcuts/8ef3669cbb894438afa1495ef9a7d542)

### [TCAW 3.0 Food Lib](https://www.icloud.com/shortcuts/a5794be1b3f14a8a994d8a8e54c12368)

### [TCAW 3.0 Food Query lib](https://www.icloud.com/shortcuts/dbd9f25c106240d0b093cbfa9c41550b)

### [TCAW 3.0 Storage lib](https://www.icloud.com/shortcuts/9b7295cc759745bfbdd84c9122b6e985)

### [TCAW 3.0 Average Calories lib](https://www.icloud.com/shortcuts/0513d363605b445cb82ec40f83000bcb)
---
3.0.1 - 2026-12-19
Changed
- Update Submenu view item text formatting
- Weight allows decimal input
- Round total Macros to tenths when viewing
- Scan Barcode moved into Food lib
- In Food Query, optional url query text to find items in more open databases
Removed
- Scan Barcode lib shortcut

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

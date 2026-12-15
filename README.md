## Track Calories and Weight
### TCAW 2.0 and 3 support lib shortcuts. 4 Shortcuts that make one "app".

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

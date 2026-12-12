## Track Calories and Weight
### TCAW 2.0 and 3 support lib shortcuts. 4 Shortcuts that make one "app".

Version 2.11 Dec 12, 2026

- Added Macros input

Version 2.1 Dec 10, 2026

- Added dynamic item creation for main menu

What this means:
  - Can now add new metric to track by adding entry to `Main Menu Dictionary` below

Minor modifications:
- Added confirmation sound when metadata is stored to file
- Added support shortcuts dictionary
- Added Get Text from input under menu selected item

### [TCAW 2.0](https://www.icloud.com/shortcuts/1a2ef993b1e14de5973e47641cbf0b4d)
- Main shortcut
### [Sub menu lib](https://www.icloud.com/shortcuts/9bd0fddb9baa40718a03e57c461b593f) *Required
- Run by TCAW 2.0 for submenu
### [Storage lib](https://www.icloud.com/shortcuts/0c3354f5aa52455682d67bd1b3bdf14b) *Required
- Target this shortcut using a daily automation to automatically save inputs to data.csv
- Not directly run from TCAW 2.0
### [Average calories lib](https://www.icloud.com/shortcuts/6bf1e0df19f2497ba2d72a181bda9aa7) *Required
- Run by Storage lib for averaging calories from data.csv
### [Weekly report](https://www.icloud.com/shortcuts/ff5b5d3a9b214fa8af97f210cfc3a9c3) *Optional
- Optional for moving last input in data.csv to a Numbers file.

*Required: TCAW 2.0 will not fully function as expected.

*Optional: Numbers file will have to be manually created to use. Not run by other shortcuts.
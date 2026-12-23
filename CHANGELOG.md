## 3.0.3 - 2026-12-23
### Added
- Add food by typing barcode; helpful for fruits and vegetables
- Add new serving types for serving size in Options menu ex. tsp, tbsp, cup, can etc.

## 3.0.2 - 2026-12-20
### Added
- Custom food creation
- Edit serving size and calories when scanning food
### Changed
- Choose From food also includes custom foods
- Storage lib saving food log to dictionary json file instead of appending to txt file

## 3.0.1 - 2026-12-19
### Changed
- Update Submenu view item text formatting
- Weight allows decimal input
- Round total Macros to tenths when viewing
- Scan Barcode moved into Food lib
- In Food Query, optional url query text to find items in more open databases
### Removed
- Scan Barcode lib shortcut

## 3.0.0 - 2026-12-18
### Added
- Scan barcode to load food info from https://world.openfoodfacts.org
- Food Query stores json from get request to Files > TCAW 3.0 >
  - cache > barcode.json
  - food > food.json
- Choose from previously scanned food when adding to daily log
### Changed
- New Submenu
### Removed
- Calories and macros individual input

## 2.1.2 - 2026-12-14
### Added
- Food input
- Toggle to hide/show main menu icons in options menu
### Changed
- Food input saves to food.json instead of data.csv
- Sanitize food input in submenu shortcut

## 2.1.1 - 2026-12-12
### Added
- Macros input

## 2.1.0 - 2026-12-10
### Added
- Confirmation sound when metadata is stored to file
- `support shortcuts` dictionary
- Dynamic item creation for main menu
### Changed
- `Get text from input` under menu selected item

## 2.0.1 - 2026-11-13
### Added
- Icons added to Main Menu

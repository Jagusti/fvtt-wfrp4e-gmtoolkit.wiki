## What this does 

Adds a content maintenance option in module settings to easily re-import Toolkit macros and tables.

- It is **recommended** to use this option when upgrading to a new version of the module to ensure you have the latest macro and table content.
- Content is imported from compendium packs into the GM Toolkit Macro Directory folder or RollTable folder, depending on document type being imported.
- Existing content in the folder is removed, so any customizations should be moved to a separate location first. 
- The Maintenance dialog shows version numbers for world and compendium content, so you can more easily identify if an item has been updated for a release. 
- The Maintenance dialog also shows the database ID of the item. This can be used to identify existing duplicate world content (such as customised table or macro in a different folder location) that prevents re-importing. 

![Toolkit Maintenance](uploads/toolkit-maintenance_093.png)

### User Settings

Launch the maintenance dialog from the option in module settings to `Update GM Toolkit Content`. 

![Toolkit Maintenance Settings](uploads/toolkit-maintenance_settings_093.png)

## Conflicts / Known Issues

* No compendium content is shown if no corresponding imported content is present.
* Compendium document flags are not always updated since moving to LevelDB format. This makes version comparison less unreliable. 

## Source
- NA

## History
- Version 7.1.1. FVTT v12 Compatibility.
- Version 0.9.3. Introduce Content Maintenance. 
**What do I do?**

Using the locally stored database, here are a few calculated reports based on useful criteria. Please remember that the local database _only_ includes ACTIVE and DISABLED devices. Devices with status DEPROVISIONED are not collected and therefore not counted.

**OS Version**

Identify each unique OS Version (GAM:osVersion) across all devices and displays tally of devices per OS Version.

**Org Units**

Identify all possible Org Units (GAM:orgUnitPath) where the devices are located and display counts for each Org Unit.

**Models**

Identify all possible Models (GAM:model) in the organization and display those total counts.

**Locations**

Identify each unique Location (GAM:annotatedLocation) across all devices and displays tally of devices per Location. This is a custom field and not everyone utilizes Location.

**Screenshots**

[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-counts-osver-php-230113.png|OS Versions]]
[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-counts-model-php-230113.png|Models]]
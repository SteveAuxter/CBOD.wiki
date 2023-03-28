**Device Info**

The Serial Number (GAM:serialNumber) option searches the local database first, and, assuming it locates an exact match, then proceeds to use Advanced GAM to query Google Workspace directly. While Advanced GAM is performing the query, there is typically a short delay while the information is gathered from Google Workspace. The intention of this search is for finding detailed information for a _single_ device.

The data that is gathered from Google Workspace includes data NOT found in the local database, such as: Last Sync, Last Enrollment Time, and Recent User List.

**Clear Profiles**

The Clear Profiles sub-menu uses Advanced GAM to issue the "wipe_users" command to a device based on the Serial Number provided. The utility will query the local database first and then proceed with the command, assuming it finds a match. 

**Remote Powerwash**

The Remote Powerwash sub-menu uses Advanced GAM to issue the "powerwash" command to a device based on the Serial Number provided. The utility will query the local database first and then proceed with the command, assuming it finds a match.

**Disable/Enable**

The Disable/Enable sub-menu uses Advanced GAM to issue the "disable" or "reenable" command to a device based on the Serial Number provided and if existing device status is ACTIVE or DISABLED, respectively. The utility will query the local database first and then proceed with the command, assuming it finds a match. This utility will also update the device status in the local database so that it matches the current Google device status.

**Help**

The Help sub-menu contains basic help information and also links back to this wiki page.

**Screenshots**

[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-serial-main-php-230112.png|Serial Number results]]
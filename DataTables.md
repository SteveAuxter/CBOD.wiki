**Full List**

CREDIT https://datatables.net/ for making this a reality.

The DataTables option takes a different approach to searching the database. This page usually takes a moment to completely render because it is organizing and presenting the full database collection to you. There is a search box in the upper right corner, just above the table. As you type in the search box, your results automatically filter in real time.

As opposed to the Find & Sort search, where you're limited to searching on specific fields, the DataTables search has access to everything in the collection. For example, if there is a device where the location is "TECH" and another device where "TECH" is included as part of the notes, those will both appear when "TECH" is used in the DataTables search box.

Any column can be sorted ascending or descending by clicking the up or down arrow in the corresponding header. By default, sorting is in ascending Asset ID order whenever the page is loaded or reloaded.

One thing that typically happens with DataTables is that there is too much data to display on the screen. You may notice in the left-most column there is a green plus sign. This is a collapse/expand button and is an indicator that there is more data for that particular device, just not visible in the table. That button toggles between green plus sign and red minus sign.

There are 13 columns of relevant device data and these columns can also be toggled on/off, depending on the need. There is a Toggle Columns dropdown button for this purpose. By default, all columns are toggled on whenever the page is loaded or reloaded. Toggling column visibility does not impact searching capabilities.

Just to the left of Toggle Columns are 5 options for exporting your filtered data results.
* Copy will copy your data into your local clipboard, to be pasted into some other program.
* CSV will download a Comma Separated Values (CSV) version of your data.
* Excel will download a Microsoft Excel (XLSX) version of your data.
* PDF will download an Adobe Reader (PDF) version of your data.
* Print will make a printer-friendly version and then launch your local printer dialog.

Toggling column visibility has direct impact of these 5 export options. Whatever columns are visible are the columns that are exported. Also know that regardless of how many entries are showing, these 5 export options will gather all filtered entries. For example, if the processing message in the lower left displays "Showing 1 to 25 of 100 entries" your export or print will automatically include all 100 entries - not just the 25 that are shown.

**Help**

**Screenshots**

[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-datatables-main-php-230113_1.png|DataTables full listing]]
[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-datatables-main-php-230113_2.png|DataTables filtered results]]


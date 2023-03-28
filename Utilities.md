**Status**

This page is loosely called Status as it merely identifies whether or not you have a COLLECTION.CSV file and if your MySQL database is happy and healthy. This page will also display current Advanced GAM version and install path.

**(1) GAM to CSV**

This page - also known as "Step 1" - is used for querying Google Workspace and saving the data into a file named COLLECTION.CSV. Click the button to execute the Advanced GAM command and wait. In my experience, collecting data on approximately 5000 devices takes roughly 60 seconds. There is no progress indicator, but there is a message indicating the script has completed.

**(2) CSV to MySQL**

This page - also known as "Step 2" - is used for importing COLLECTION.CSV into the MySQL database. Click this button to perform the import, which is ridiculously fast. This step has several success messages: connecting to MySQL, database creation, table creation, and data import. If you receive error messages, you may need to consider the following step.

CREDIT https://gist.github.com/stavrossk/0f513ccbfe7882870ab1 for the code borrowed here.

**Empty MySQL DB**

This isn't an official step, but it could be considered "Step 1<sup>1</sup>/<sub>2</sub>" by some. During initial setup, you only need "Step 1" and "Step 2" (see above) as you're starting with a new installation and fresh data. However, if you need to update your COLLECTION.CSV and re-import any changes into the MySQL database, you will need to empty the database _first_ before doing so. If you attempt to execute "Step 2" when the database already exists, it will inform you and not run the import.

This step is also ridiculously fast.

**Help**

The Help sub-menu contains basic help information and also links back to this wiki page.
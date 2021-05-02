## Synchronization Concepts

### Provided Tools
LiamRank provides a plethora of tools to help users share results in a variety of networked and non-networked configurations. All tools currently require admin privileges to use.

#### Upload to Server
Any client can upload its results to a custom server's `/uploads` directory. This does not immediately share the results with any other clients, but does make them available through that custom server.

#### Import from Server
As mentioned above, a custom server can maintain a set of results to share with other clients. Theoretically, any client can pull these results down, however, some browsers prevent pulling data from unknown servers. This will always work when the client is that of the custom server.

#### Export to Zip
Any client can export its raw data to a zip archive. This includes both result and event data (not images). So, if other clients need event data, but cannot access an internet connection this method can be used.

#### Import from Zip
Any client can also import results and event data from a zip archive. Event data will not be overridden if it already exists for the current event. If that is a problem, the "Reset" function can be of use, but don't forget to backup any results the client may have.

#### Export to CSV
Any client can export a combined set of its results to a CSV file. This file may be viewed in any spreadsheeting program, such as Excel.

#### Process from CSV
A basic script, `/python/csv2xls.py`, exists to help a user convert an exported CSV file to a more organized XLS spreadsheet.

### Transfer Methods
Valid non-controversial transfer methods include Ethernet connections, cellular networks, and manual file transfer with a flash drive. QR codes and NFC transfer have been tried and considered, but both limit the maximum transfer size and provide relatively slow transfer rates.

### Concepts

#### Central Server
A single custom server can act as a hub, to have results uploaded to. This upload could happen over a wired or cellular network connection, periodically throughout the event. The central server would maintain a copy of all results.

#### Mesh File Transfer
Using zip export/import, any clients may export their results. Then using either manual or network file transfer results may be moved to another client and be imported. Tentral client would maintain a copy of all results.

#### Central Client
If possible on all devices, custom servers can be run on all clients and results can be pulled from clients after they push results to their server. Tentral client would maintain a copy of all results.

#### Worse Mesh File Transfer
Using export to a local custom server, clients may effectively export their results to JSON files. These files would then have to be found in the server's `/uploads` directory then manually or network file transfered to another custom server. The central server would maintain a copy of all results.

#### Data Export
Results may be exported to a CSV file, then using the csv2xls conversion script, turned into an XLS file. Only a spreadsheeting program like Excel would be able to view all results.
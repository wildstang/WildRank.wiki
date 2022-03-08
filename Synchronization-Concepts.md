## Provided Tools
WildRank's data transfer tools have been consolidated to center around a single "Transfer Raw Data" page. This page allows selective transfer of any app data over either network or file transfer using zip archives.

### Local Transfer
The most straight-forward way to transfer data is a local file transfer. The selected data types will have their raw data files exported into a zip archive that can be downloaded to the device or attached storage. Once moved to another device the zip archive can be selected and selectively imported from.

### Server Transfer
Server transfers work exactly like local transfer but instead the zip archive is automatically transferred to and from a central server. However, there are more catches with this method. Most browsers block accessing other servers via the opposite HTTPS configuration making it difficult to transfer between a master server and local instances.

### Export to CSV
Any client can export a combined set of its results to a CSV file. This file may be viewed in any spreadsheeting program, such as Excel.

## Transfer Methods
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
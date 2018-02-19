This wiki is to serve as a description of the core functionality of the scraper. In principle it accepts a list of whitelisted project stat websites and user CPIDs as input and returns a data structure containing gridcoin user magnitude.

Currently the distributed research data is fetched from the project servers every 12.5 hours (45,000 seconds). The utility should be divided into three main functionalities: Downloading the project files, filling them into a local sqlite3 database and then using the data to construct the quorum hash and superblock data. 

Functionally this can be partitioned into the following tasks:

### Get Researchers

This syncs the required researcher data that is contained in the beacons. It would make sense to store this data in the database as well. In 3ullshark's implementation he uses the Researchers table for this. 

### Get Whitelist

This gets the hard coded whitelist, it contains pairs of project names and websites. Not sure yet if it is a good idea to add it to database as well.

### Download Team and User XML files

This downloads all the stats xml files. Iterate through the list of project websites and download the stat files for both the user.gz and team.gz files. Check first if the local data is older than the remote data by comparing the headers returned by the get request, before downloading the full data. Save each of the projects' user and team gunzip files with the project name prepended to avoid naming conflicts. 

### Assign Gridcoin Team Ids

Check that each team file is newer than the previous superblock. If it is younger, extract each gunzipped team file directly into an xml stream. find the gridcoin team id for each project and write it into the project table.

### Sync User Stats

Check that each team file is newer than the previous superblock. If it is younger, extract each gunzipped user file directly into an xml stream, find the users with the Gridcoin team Id and calculate their RAC from the avg time and credits. If the RAC is above some threshold (10 for now), then write their ProjectId, CPID and RAC into the Project Researcher table.  

### Calculate Magnitudes

Please see [3ullshark's implementation](https://github.com/3ullShark/Gridcoin-Research/blob/dotnetcore/contrib/Gridcoin-DPOR/src/GridcoinDPOR/Data/DataSynchronizer.cs#L415) for a clean example of the magnitude calculation.

### Construct Superblock and Quorum Hash

This needs to be completely reworked in the code, the superblock data is currently not very size efficient. In future it should be encoded as a binary representation of magnitude and cpid pairs. The current neural (quorum) hash also uses MD5, which should be discouraged. Keccak can easily be used for this. 
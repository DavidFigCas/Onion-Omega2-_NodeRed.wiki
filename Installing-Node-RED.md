`opkg update `

`opkg install oos-app-nodered`

**Running with all memory**
in the file `/etc/init.d/nodered`

`vi /etc/init.d/nodered`

`node --max-old-space-size=1023 /usr/lib/node_modules/node-red/red.js`

**Install dashboard**
To install the stable version use the `**Menu - Manage palette**`  option and search for `node-red-dashboard` , or run the following command in your Node-RED user directory (typically `~/.node-red` ):

`npm i node-red-dashboard`


Also is important activate the projects option.
Edit the file 
`vi /.node-red/settings.json`
and change the argument flase for true
and give access to the root usser at the project directory

chmod 777 projects
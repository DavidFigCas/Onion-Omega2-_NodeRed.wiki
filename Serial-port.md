There is not posible install serial port fron Manage Palette, use this procedure instead

https://www.youtube.com/watch?v=gseZl8Ml0l8

https://github.com/t2t-sonbui/Node-Red-Omega-2


In the File of /.node-red/node-modules/package-lock.json 

Delete the duplicate **Debug** using the 4.0.1 version, maybe that was the problem, debug window uses 2.2.1 version original
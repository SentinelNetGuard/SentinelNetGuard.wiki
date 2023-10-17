# General Structural Overview
The structure of SentinelNetGuard as a project can be thought of as a net of parts working together. The webserver acts as a wall to bounce requests off of for the other parts of the project. API-like requests are being sent from the SentinelNetGuard Secure Connect application and the node server where they can access and get information needed to run. The information in question can include parts such as non-sensitive information about clients, connection information, checks for validation of user details etcetera.

The node acts like a middleman and a central point of communication for clients. The node can be hosted on any host that supports python. This includes Ubuntu servers, Raspberry Pi's, CentOS, etc. Which makes it quick and easy to set up a node server that works universally on most OSes. The node aims to be temporary, which means that the data and files used for hosting the node will permanently be deleted of the system(A future feature to come is also auto-shutdown of the system after a node has been created allowing seamless node hosting and then automatically shutdown when no longer needed).

The desktop application, A.K.A SentinelNetGuard Secure Connect is a simple application that handles the connection to a hosted node. The SentinelNetGuard Secure Connect will NOT work on it's own and is dependent of a node to connect with. The SentinelNetGuard Secure Connect is used to connect to a node, it will contact the webserver to fetch node information, but also to login to the client.

Worth noting is, no database information is handled outside of the webserver, which limits the exposure of sensitive data and enhances data security. And creates a smaller attack surface for bad actors.

***

### Webserver(Apache2)
Currently privately hosted(Could be made public with source in the future).

### Database(MariaDB)
Hosted privately but does not permanently contain any sensitive information that can later be connected to the host location. Only during a hosted session will the IP address of the node be stored to make connections to the socket server possible.

### Desktop Application(Tauri)
The desktop application[SentinelNetGuard Secure Connect] makes connecting to a hosted node possible. Built with JavaScript, HTML, CSS, Rust.

### Node Server
The part of the project where the node is hosted at. The node server is coded in python and using sockets to hold data transmission. The node server keeps track of connected clients and handles the traffic between them. It also broadcasts the public encryption keys of the connected clients. The node server has an option to log activity but everything else should be stored in memory. The node server has a config file in /opt/SentinelNetGuard (if installed using setup-script) where settings can be adjusted to personal preference.

***

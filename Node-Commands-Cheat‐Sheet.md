### Whitelist
Whitelist is enabled by default on all nodes, and it is recommended that this is kept this way to prevent unauthorized access to the chatroom. To whitelist a user on your new chatroom you can use the command: /whitelist ´client alias´
EX:
```
/whitelist <Alias>
```
The whitelist command will add the client alias to the whitelist and the client with that exact alias will be able to connect.

### List all whitelisted Aliases
```
/whitelist list
```
Shows help commands in node terminal window.

### Stop the Node
To stop the node you can simply type /stop in the node command window. But if it hangs, you can simply press Ctrl+C to cancel it. To make sure it's properly closed you can also check if anything is running on port 59923(or custom port if set) as this is the port that the server-socket will be hosted on.
```
/stop
```

### Broadcast message to all clients
```
/say <message>
```

### Help
```
/help
```
Shows help commands in node terminal window.

### Clear the terminal window
```
/clear
```

### List all connected Clients
```
/list
```
Shows you a list of all currently connected clients and their IP-addresses.

### Kick client
```
/kick <Alias>
```
Closes the connection with the specified client.

### Send direct message to client
```
/dm <Alias> <Message>
```
Sends a message only to this specific client. Will show up as [NODE]: <Message>


### Blacklist Client
```
/blacklist <Alias>
```
Blacklists and technically speaking "Bans" the client from the node.
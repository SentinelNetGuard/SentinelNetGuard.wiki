The LOX/L.O.X/L(x) Proxy is a passthrough proxy specifically designed for the SentinelNetGuard project. It allows for seamless data transportation.

## What?

### Overly complicated name?
LOX stand for “Leverage Of X”, meaning that it is a leverage of the variable X. X here stands for data of some kind. Only a fancy name for something that probably did not need one. But why not. Therefor, no explanation for why, only how.

### The proxy itself
This proxy server is a simple proxy designed and developed for the SentinelNetGuard, by SentinelNetGuard. It is mainly designed to be used together with the project as a whole, could be as a bridge between client and server, client and website, or such. The goal of L(x) is to be modular and dynamic to allow it to be used in different situations and in different ways. In the current state everything you find in this wiki might not be fully implemented and updates are expected in the future.

### Security
In the current state there is no encryption or such implemented. In the future, encryption is planned to be used when the proxy is used in combination with the other parts of the project, where the encryption key will be generated individually from the users details. The encryption that is planned to be implemented will use a different kind of approach where it will only be used between client and server. Where the Node being hosted will already keep the traffic encrypted when performing requests to APIs and the database. If this were to be breached, the information getting out will not be sensitive since the majority of the requests being made over internet are encrypted. And since the whole SentinelNetGuard project is using the "1 public data + 1 private data to fetch 1 private". Which means to fetch semi-sensitive information from the webserver API(only gateway to database) the client and Node will use two parts. These parts should by default be encrypted and for a bad actor to be able to get these details, they would most likely have to fetch the details in an unencrypted form in a peep-hole somewhere.

## Setup
The proxy is planned to be available for both Windows and Linux hosts, though Linux hosts are recommended. For the moment being no public code is available. This will change in the future when a full release of the proxy is in a fully working state.


## FAQ
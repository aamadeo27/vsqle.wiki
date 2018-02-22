## Getting Started
VSQLE is a web based SQL editor for VoltDB.
Download or clone the project
```
git clone https://github.com/aamadeo27/vsqle.git
```
### Prerequisites

[NodeJS](https://nodejs.org) v8 or later

### Installing
```
cd client/
npm install
npm run build
cd ../server/
npm install
```

### config.json
```
{
    "key" : "server.key",
    "cert" : "server.crt",
    ["ca" : "ca.crt",]
    "origin" : "http://host:port",
    "port" : 8084,
    "voltdbPort" : 21212,
    "loginDelay": 1200
}
```

`"key","cert"[,"ca"]` : The server runs on https so it needs a server private key, a server certificate and optionally a ca certificate.

`"origin"` : It defines a domain to allow CORS

`"port"` : Port of the vsqle server

`"voltdbPort"` : Port of the voltdb server

`"loginDelay"` : It's a delay used to wait for errors in a Login operation to the database.

## Run
```
cd server/
node server.js
```

![Screenshot](https://i.imgur.com/dIIu5J6.png)
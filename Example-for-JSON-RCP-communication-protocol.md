### JSON-RCP communication protocol between Unipager/DAPNET-Proxy and DAPNET-Core

Überarbeitung Ralf DH3WR 13.3.2018: Anpassung an JSON-RPC

Erklärung:
--> für eine Nachricht vom Client an der Server,
<-- für Nachricht an Client

### Login Unipager:
--> { "jsonrpc": "2.0", "method": "login",
  "params": {
    "software": "Unipager",
    "version": "1.0.2",
    "type": "Audio",
    "callsign": "db0abc",
    "authkey": "VERYSECRET"
  },
  "id": 1}

### Login DAPNET-Proxy with PR340:
--> { "jsonrpc": "2.0", "method": "login",
  "params": {
    "software": "PR430",
    "version": "v0.57-SCP-#234567",
    "callsign": "db0abc",
    "authkey": "VERYSECRET",
    "proxyused": true,
    "proxyversion": "1.2.3"
  },
  "id": 1}

### Login DAPNET-Proxy with RPC/XOS:
--> { "jsonrpc": "2.0", "method": "login",
  "params": {
    "software": "RPC/XOS",
    "version": "v2.2.0pre32-SCP-#2345678",
    "callsign": "db0abc",
    "authkey": "VERYSECRET",
    "proxyused": true,
    "proxyversion": "1.2.3"
  },
  "id": 1}
### Login DAPNET-Proxy with uPSDrpc/XOS:
--> { "jsonrpc": "2.0", "method": "login",
  "params": {
    "software": "uPSDrpc/XOS",
    "version": "v1.0b-SCP-#2345678",
    "callsign": "db0abc",
    "authkey": "VERYSECRET",
    "proxyused": true,
    "proxyversion": "1.2.3"
  },
  "id": 1}

### Answer from DAPNET-CORE if credentials ok:
<-- { "jsonrpc": "2.0", "result": "LoginOK", "id": 1}

### Answer from DAPNET-CORE if callsign not found:
<-- {"jsonrpc": "2.0", "error": {"code": -32000, "message": "Transmitter callsing not found on DAPNET"}, "id": "1"}

### Answer from DAPNET-CORE if callsign found, but credentials not right:
<-- {"jsonrpc": "2.0", "error": {"code": -32001, "message": "Transmitter callsing found on DAPNET, but AuthKey not correct"}, "id": "1"}


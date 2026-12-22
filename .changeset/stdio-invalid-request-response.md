---
'@modelcontextprotocol/server': patch
---

`StdioServerTransport` now answers a request that is not a valid JSON-RPC message (for example `"params": null`) with a `-32600` error carrying the request's id, as the HTTP entry does, instead of dropping it and leaving the client to time out.

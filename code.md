```
//index.js
 
var express = require('express');
 
const app = express();
const port = 8000;
 
app.use(express.static('view'))
 
var http = require('http');
var httpProxy = require('http-proxy');
var proxy = httpProxy.createProxyServer({});
 
proxy.on('proxyReq', function (proxyReq, req) {
    proxyReq.setHeader('X-WEBAUTH-USER', 'admin')
});
 
proxy.on('proxyRes', function (proxyRes, req, res) {
    res.setHeader('Access-Control-Allow-Origin', '*');
});
 
proxy.on('error', function (err, req, res) {
    res.writeHead(500, {'Content-Type': 'text/plain'});
    res.end("An error occured");
});

app.get("/test/*", function (req, res) {
    res.json({'status': 1})
    // proxy.web(req, res, {
    //     target: 'http://localhost:3000/grafana', // link to our target service
    //     secure: false
    // });
})

app.all("/grafana/*", function (req, res) {
    // Handle the request here
    console.log("Forwarding...", req.url)
    proxy.web(req, res, {
        target: 'http://localhost:3000/', // link to our target service
        secure: false
    });
    // res.send("Received a request for a path starting with 'grafana/'");
});

app.get("*", function (req, res) {
    res.redirect("/grafana/");
});

// app.all("/*", function (req, res) {
//     console.log("Forwarding...", req.url)
//     proxy.web(req, res, {
//         target: 'http://localhost:3000/', // link to our target service
//         secure: false
//     });
// })
 
app.listen(port,
    () => console.log(`Listening on port ${port}!`))
```


```
from starlette.requests import Request
from starlette.responses import StreamingResponse
from starlette.background import BackgroundTask
from starlette.datastructures import MutableHeaders
from fastapi import FastAPI
import httpx
import uvicorn

app = FastAPI()

client = httpx.AsyncClient(base_url="http://localhost:3000/")

async def _reverse_proxy(request: Request):
    print(request.url)
    url = httpx.URL(path=request.url.path,
                    query=request.url.query.encode("utf-8"))
    new_header = MutableHeaders(request.headers)
    new_header["X-WEBAUTH-USER"]="admin"
    # request.headers = new_header
    # request.scope.update(headers=request.headers.raw)
    # print(request.headers)
    # headers = request.headers.raw.copy()  # Create a copy of the request headers
    # headers["X-WEBAUTH-USER"] = 'user'  # Add a custom header
    
    rp_req = client.build_request(request.method, url,
                                  headers=new_header,
                                  content=await request.body())
    rp_resp = await client.send(rp_req, stream=True)
    return StreamingResponse(
        rp_resp.aiter_raw(),
        status_code=rp_resp.status_code,
        headers=rp_resp.headers,
        background=BackgroundTask(rp_resp.aclose),
    )


app.add_route("/grafana/{path:path}",
              _reverse_proxy, ["GET", "POST"])
app.add_route("/*",
              _reverse_proxy, ["GET", "POST"])
# app.add_route("/{path:path}",
#               _reverse_proxy, ["GET", "POST"])


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8001)
```


```
[server]
domain = localhost
root_url = %(protocol)s://%(domain)s:%(http_port)s/grafana
serve_from_sub_path = true
```
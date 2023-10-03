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
    url = httpx.URL(path=request.url.path,
                    query=request.url.query.encode("utf-8"))
    new_header = MutableHeaders(request.headers)
    new_header["X-WEBAUTH-USER"]="user"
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

app.add_route("/{path:path}",
              _reverse_proxy, ["GET", "POST"])


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```
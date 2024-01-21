```
from fastapi import FastAPI, Request, HTTPException, Depends, status
from authlib.integrations.httpx_client import AsyncOAuth2Client
from starlette.responses import RedirectResponse
from starlette.config import Config
import requests, json
from jose import jwt

app = FastAPI()

config = Config(".env")  # reads values from .env file

client_id = "pyoidc"
client_secret = "501E0FAMPFZaQ5gqhLTSfFpA1XzHkilC"
client_redirect_uri = "http://localhost:8100/authenticate/callback"
base_url = 'http://localhost:8100'

client = AsyncOAuth2Client(client_id=client_id, 
                           client_secret=client_secret,
                           redirect_uri=client_redirect_uri,
                           scope='openid',
                           auth_url='http://localhost:8080/realms/myrealm/protocol/openid-connect/auth',
                           token_url='http://localhost:8080/realms/myrealm/protocol/openid-connect/token',
                           revocation_url='http://localhost:8080/realms/myrealm/protocol/openid-connect/logout')

@app.get("/login")
async def login(request: Request):
    redirect_uri = "http://localhost:8080/realms/myrealm/protocol/openid-connect/auth"
    auth_url = client.create_authorization_url(redirect_uri, code_challenge='CIHRs3qm599j411grK-cDQNU0mFQaDHyajSrQcqOeBA', code_challenge_method='S256')
    # return RedirectResponse(auth_url[0])
    return auth_url[0]  



@app.get("/logout")
async def logout(request: Request):
    logout_uri = "http://localhost:8080/realms/myrealm/protocol/openid-connect/logout"
    await client.revoke_token(logout_uri, )
    return RedirectResponse(base_url)

@app.get("/authenticate")
async def auth(request: Request):
    code = request.query_params.get("code")
    state = request.query_params.get("state")
    # # send post request to token endpoint http://localhost:8080/keycloak/auth/realms/test_realm/protocol/openid-connect/token
    url = "http://localhost:8080/realms/myrealm/protocol/openid-connect/token"
    payload=f'grant_type=authorization_code&code={code}&client_id={client_id}&redirect_uri={client_redirect_uri}&client_secret={client_secret}&code_challenge=CIHRs3qm599j411grK-cDQNU0mFQaDHyajSrQcqOeBA&state={state}&code_verifier=7f94eb9d7e90dc927ab21f3b1183443a6e5aeba305e935c233780620'
    headers = {
    'Content-Type': 'application/x-www-form-urlencoded'
    }
    
    response = requests.request("POST", url, headers=headers, data=payload)

    token = response.text
    # convert to dict
    token = json.loads(token)
    # print(token['id_token'])
    return token

@app.get("/authenticate/callback")
async def auth_callback(request: Request, token: dict = Depends(auth)):
    # print token information to the console
    print("TOKEN!!!")
    print(token)
    id_token = ''
    access_token = ''
    if 'id_token' in token:
        id_token = token['id_token']
    
    if 'access_token' in token:
        access_token = token['access_token']
        
    return {"id+token": id_token, "access_token": access_token}


@app.get("/")
async def index():
    return {"message": "Hello World"}




# For anyone having this ussue but with spring, i solved by implementing the code_verifier like this:

# generate code_verifier from a ramdom string through this link: https://example-app.com/pkce
# generate code_challenge from code_verifier using the same link as above
# authorize user using the code_challenge generated in item 2
# request token using the code_verifier generated in item 1
# i followed these tutorials:

# https://developers.arcgis.com/rest/users-groups-and-items/authentication.htm#ESRI_SECTION3_72BB056056CB4F35A1A17EF1D3BEBEA6
# https://auth0.com/docs/get-started/authentication-and-authorization-flow/add-login-using-the-authorization-code-flow-with-pkce#create-code-verifier


```
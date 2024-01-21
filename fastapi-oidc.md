```


import requests

# Set the OIDC userinfo endpoint URL
userinfo_endpoint = 'http://localhost:8080/realms/myrealm/protocol/openid-connect/userinfo'

# Set the access token obtained after authentication
access_token = "xxxQ"

# Set the Authorization header with the access token
headers = {
    'Authorization': f'Bearer {access_token}'
}

# Send a GET request to the userinfo endpoint with the Authorization header
response = requests.get(userinfo_endpoint, headers=headers)

# Check if the request was successful (status code 200)
if response.status_code == 200:
    user_info = response.json()
    # Process the user information
    print(user_info)
else:
    print('Error requesting user information:', response.status_code)
    
    


# Set the OIDC token introspection endpoint URL
introspection_endpoint = 'http://localhost:8080/realms/myrealm/protocol/openid-connect/token/introspect'

# Set the access token obtained after authentication

# Set the client ID and client secret
client_id = "pyoidc"
client_secret = "501E0FAMPFZaQ5gqhLTSfFpA1XzHkilC"

# Set the form data for the introspection request
data = {
    'token': access_token,
    'client_id': client_id,
    'client_secret': client_secret
}

# Send a POST request to the introspection endpoint with the form data
response = requests.post(introspection_endpoint, data=data)

# Check if the request was successful (status code 200)
if response.status_code == 200:
    user_info = response.json()
    # Process the user information
    print(user_info)
else:
    print('Error requesting user information:', response.status_code)
```
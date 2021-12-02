Initial steps:  
node client.js  
node authorization-server.js  
node protected-resource.js  

**Step 1:**
User browses to http://localhost:9000/authorize.   
The code in app.get('/authorize',(re,res)=>{}) is run.   
This code does a redirection to the authorize endpoint ( config.authorizationEndpoint ) of authorization-server.js.  
The actual value is http://localhost:9001/authorize.  
Before redirection query parameters are set.  The query parameters set are  
'response-type'='code', 'client_id', 'redirect_uri, 'scope' and 'state'.  
The 'redirect_uri' has value http://localhost:9000/callback and is the redirect_uri of the client.  
The value of 'scope' is 'permission:name permission:date_of_birth'. 
These are the values that the authorization-server.js allows the protected-resorce.js to access from the user-info.js endpoint.  
The value of scope is a random string.  
**Step 2:**  
The client.js makes a GET request to the client redirect_uri at http://localhost:9000/callback containing 'code' as a query parameter.  
This is the code in app.get('/callback',(req, res)=> {} ) is run. At this point the authorization code is known.  
The authorization code is exchanged for an access token using a POST request to the token endpoint. If successful this is followed by a GET request to the user endpoint to retrieve user data using the authorization header: 'Bearer + access_token'. If successful up to this point the protected resource is accessed and the user data is supplied while accessing the resource.  
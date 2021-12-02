Initial steps:  
node client.js  
node authorization-server.js  
node protected-resource..js  

Step 1:
User browses to http://localhost:/authorize:9000.   
The code in app.get('/authorize',(re,res)=>{}) is run.   
This code does a redirection to the authorize endpoint ( config.authorizationEndpoint ) of authorization-server.js.  
The actual value is http://localhost:9001/authorize.  
Before redirection query parameters are set.  The query parameters set are  
'response-type'='code', 'client_id', 'redirect_uri, 'scope' and 'state'.  
The 'redirect_uri' has value http://localhost:9000/callback and is the redirect_uri of the client.  
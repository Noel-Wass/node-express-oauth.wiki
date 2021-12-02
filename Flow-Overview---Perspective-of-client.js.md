Initial steps:  
node client.js  
node authorization-server.js  
node protected-resource..js  

Step 1:
User browses to http://localhost:/authorize:9000.   
The code in app.get('/authorize',(re,res)=>{}) is run.   
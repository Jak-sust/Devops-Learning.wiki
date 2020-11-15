First create a folder named node_app and inside it create files:
node_app/package.json
```
{
  "name": "node_app",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.17.1"
  }
}
```
node_app/index.js
```
'use strict';

const express = require('express');

// Constants
const PORT = 5000;
const HOST = '0.0.0.0';

// App
const app = express();
app.get('/', async (req, res) => {

	var a = parseInt(req.query.a);
    var b = parseInt(req.query.b);

    var c = a + b;

    res.status(200).send('Result is : ' + c);


});

app.listen(PORT, HOST);
console.log(`Running on http://${HOST}:${PORT}`);

```

node_app/Dockerfile
```
FROM node 
WORKDIR /usr/src/app
COPY . .
RUN npm install
EXPOSE 5000
CMD ["node", "index.js"]
```
Now command : 
```
sudo docker build -t node_app .
```
to create container: 
```
sudo docker run -it --name node_api_container -d node_app:latest
```
for ip address inspect container: sudo docker inspect node_api_containe 

Now create another folder named nginx_gateway and create files:

nginx_gateway/nginx.conf
```
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    location / {
        proxy_pass   http://172.17.0.2:5000; #ip address from node_app container
    }

}


```
nginx_gateway/Dockerfile
```
FROM nginx
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
```
command for build: 
```
sudo docker build -t nginx_gateway .
```
Command for create container: 
```
sudo docker run -it --rm -p 8081:80 --name nginx_gateway_container -d nginx_gateway:latest
```
Now if we hit browser with http://localhost:8081?a=4&b=3 , we will see Result is 7
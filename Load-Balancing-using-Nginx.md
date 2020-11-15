 Create a folder named server1. Inside that folder create a html page:
server1/index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nginx server1</title>
</head>
<body>
    <h1>It's from server1</h1>
</body>
</html>
```
Now create a docker file :
server1/Dockerfile
```
FROM nginx
COPY ./index.html /usr/share/nginx/html/index.html
```

now command to build docker image : 
```
sudo docker build -t server1 .
```
to create server1_container container : 
``` 
sudo docker run -it -p 8082:80 --name server1_container -d server1:latest
```
To get ip address of this container : 
```
sudo docker inspect server1_container
```

In similyar way, create another folder named server2 with html page:
server2/index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nginx server2</title>
</head>
<body>
    <h1>It's from server2</h1>
</body>
</html>
```
server2/Dockerfile
```
FROM nginx
COPY ./index.html /usr/share/nginx/html/index.html
```

and command to build 2nd docker image : 
```
sudo docker build -t server2 .
```
create server2_container container : 
```
sudo docker run -it -p 8083:80 --name server2_container -d server2:latest
```
To get ip address of this container : 
```
sudo docker inspect server2_container

```

Now out this two folder create another folder named load_balancer and inside it create two file:
load_balancer/nginx.conf
```
upstream backend {
	server 172.17.0.2; #ip address from server1_container
	server 172.17.0.3; #ip address from serer2_container
}
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    location / {
        proxy_pass   http://backend;
    }
}
```

load_balancer/Dockerfile
```
FROM nginx 
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
```

now command : 
```
sudo docker build -t loader_balancer .
```
to create load balancer container: 
```
sudo docker run -it -p 8084:80 --name load_balancer_container -d load_balancer:latest
```

Now hit browser with http://localhost:8084.
It will show message from server1_container or server2_container with browser refresh.



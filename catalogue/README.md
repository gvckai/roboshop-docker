# NODE JS
 - install node js
 - create roboshop user
 - create app directory
 - download code
 - install dependencies 
 - create systemctl service file
 - runthe service 

 ## in docker container names are used for DNS purpose 
 ```
 docker logs catalogue
 docker inspect catalogue
 ```
 there is small net work thing when we installed docker
 - on network is created when installed docker that is calld docker zero
## you con not connect containers using thair name space as DNS if you are using default network

## docker always recommends to create own network 
```
docker network 
docker network create roboshop
docker network list
```
docker network list
|NETWORK ID|NAME|DRIVER|SCOPE|
|---|---|---|---|
|dca516bcd423|   bridge|     bridge|    local|
|27e8ea274f4c|   host|       host|      local|
|4b2dd2df9e5b|   none|       null|      local|
|68df009eccf2|   roboshop|   bridge|    local|

we can connect network to catalogue and mongodb which we have created own network called roboshop
```
docker network connect roboshop catalogue
docker network connect roboshop mongodb
```
## build the image 
 - docker buil
## run the image
 - docker run
 ## docker networks
  - 1. bridge network: default network in docker, when we install docker creates virtual network interface by default, containers get IP from this is default.
   - containers comunicate only through IP address but no through names. each time container restart we get diff IP
   - docker recommends to create user defined bridge network where container name used as DNS
## host network: docker uses host network directly. there is no saparate network for docker container directly uses host port and network.
 - before running below command 
   - login docker hub
    ```
     docker login -u gvckcna
     ``
     then provide password
docker run -d --network host nginix
- docker run -d --name mongodb --network roboshop mongodb:1.0.0
- docker build -t catalogue:1.0.0 .
- docker run -d --name catalogue --network roboshop catalogue:1.0.0
- docker logs -f catalogue
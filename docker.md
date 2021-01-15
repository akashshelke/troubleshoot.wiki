--create image
#cat Dockerfile
FROM centos:latest
RUN yum update -y 
RUN yum install httpd -y 
ENTRYPOINT ["/usr/sbin/httpd", "-D", "FOREGROUND"]

#docker build . -t akash:firstimage    --> this will search for Dockerfile in current dir and will create an image with repo akash and name firstimage

#docker image list -->>verify image 
#docker run -d -p 8000:80 akash:firstimage -->>run image
#docker ps -a -->>check container id
#docker exec -it <caontainer id> bash  -->>to login to container or run command ov er container
#docker run -it --entrypoint sh akash:firstimage -->to shell login to container for troublehsooting if container runs and die immediately.


--move images
#docker -save -o /opt/imagename.tar.gz akash:firstimage
#scp   /opt/imagename.tar.gz to new node 
#docker load -i /opt/imagename.tar.gz 



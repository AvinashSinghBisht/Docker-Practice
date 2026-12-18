# Docker-Practice
1) docker --version

2) docker info

3) docker run hello-world

4) docker ps        --  To ckeck Running containers

5) docker ps -a     -- To check all stopped and running containers

6) docker images    -- To see all downloaded images

7) docker run -d --name my-nginx -p 8080:80 nginx
    docker run	    --  Container create aur start
    -d	            --  Background mein run
    --name my-nginx	--  Container ka naam
    -p 8080:80	    --  Port mapping
    nginx	        --  Docker image

ADD Instruction
Kisi URL se, kisi git 
# Create machine

docker-machine create --driver virtualbox manager

docker-machine create --driver virtualbox worker1

docker-machine create --driver virtualbox worker2

eval $(docker-machine env manager)

docker-machine ls   (* is active)

# Pull Image

docker pull rahulsharesth/myimage

docker run -itd --name cat-app -p 8000:5000 rahulsharesth/myimage

docker-machine ls

Example - 
192.168.99.100:2376 manager
192.168.99.101:2376 worker1
192.168.99.102:2376 worker2

http://192.168.99.100:8000


# Swarm

docker swarm init --advertise-addr 192.168.99.100:2376

eval $(docker-machine env worker1)

docker swarm join 192.168.99.102:2376

http://192.168.99.102:8000
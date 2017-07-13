Sonata's VNF monitoring client is used in order to gather monitoring data from VM's linux kernel (/proc/stat/, /proc/dev/net etc) and push them to monitoring server. 
The url of the pushgateway monitoring server must be set in node.conf file 

Supported monitoring metrics are:
 * cpu usage
 * memory usage
 * disk usage 
 * network traffic (transmitted bytes, received bytes, packets per second, bytes per second)

### Dependencies
 * python 2.7

### Installation
a. From code
```
export PROM_SRV=http://<pushgateway>:<port>/metrics
export NODE_NAME=VNF_1
sudo python sonmonprobe.py
```

b. Using container
```
sudo docker build -t son-vm-probe .
sudo docker run -d --name son-vm-probe -e NODE_NAME=VNF_1 -e PROM_SRV=http://<pushgateway_ip>:<port>/metrics --net="host" --privileged=true  -v /proc:/myhost/proc -v /:/rootfs:ro son-vm-probe
```
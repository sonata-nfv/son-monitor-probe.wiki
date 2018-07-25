5GTango/Sonata service platform monitoring client is used in order to gather monitoring data from VM and containers which hosts Sonata's services and push them to the monitoring server. 

Supported monitoring metrics are:
 * cpu usage
 * memory usage
 * disk usage 
 * network traffic

### Dependencies
 * python 2.7
 * docker-engine 1.10.2

## Installation

**Build container**
```
git clone https://github.com/sonata-nfv/son-monitor-probe.git
cd son-monitor-probe
sudo docker build -f sp_mon/Dockerfile -t son-sp-mon .
```

**Run monitoring probe as container**
```
sudo docker run --net="host" -e "NODE_NAME=INT-SRV-1" -e "PROM_SRV=http://sp.int2.sonata-nfv.eu:9091/metrics" --privileged=true -d -v /var/run/docker.sock:/var/run/docker.sock -v /proc:/myhost/proc -v /:/rootfs:ro son-sp-mon
```

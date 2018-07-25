<p align="center"><img src="https://github.com/sonata-nfv/son-monitor/wiki/images/sonata-5gtango-logo-500px.png" /></p>

# 5GTango/Sonata Monitoring Probes
<p align="justify">One of the important issues to be addressed in this new era of 5G service management is related to network and service monitoring, demanding for the collection and processing of network, computation and storage resources involved in the lifecycle management of 5G services. So, It is important to collect monitoring data from as many as possible sources. In the implemented framework, there are four different types of sources for collecting data: 


 * OpenStack exporter that uses OpenStack API to collect data from all [[cloud infrastructures (openstack)|VIM monitoring]] 
 * VM exporter that collects data from Virtual Machines (VMs) hosting [[VNFs|VNF monitoring]]
 * VM and container exporter which runs inside the [[Service Platform|SP monitoring]] to collect data from its performance 
 * OpenFlow exporter that utilizes [[OpenDayLight API|ODL monitoring]] to collect data from the OpenFlow controller 
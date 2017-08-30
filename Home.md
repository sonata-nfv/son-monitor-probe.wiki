<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/sonata_logo_400px.png" /></p>

# Sonata's Monitoring Probes
One of the important issues to be addressed in this new era of 5G service management is related to network and service monitoring, demanding for the collection and processing of network, computation and storage resources involved in the lifecycle management of 5G services. So, It is important to collect monitoring data from as many as possible sources. In the implemented framework, there are four different types of sources for collecting data: 


Sonata's monitoring system provides four monitoring probes: 
 * OpenStack exporter that uses OpenStack API to collect data from all OpenStack components [[Cloud infrastuctures (openstack)|VIM monitoring]] 
 * VM exporter that collects data from Virtual Machines (VMs) hosting VNFs [[VNFs|VNF monitoring]]
 * VM and container exporter which runs inside the SP to collect data from its performance [[Service Platform|SP monitoring]]
 * OpenFlow exporter that utilizes OpenDayLight API to collect data from the OpenFlow controller [[ODL server|ODL monitoring]]

![scope HLD](https://raw.githubusercontent.com/openebs/scope/arch-diagram/imgs/weave-scope-hld-arch.png)

#### Weave scope probe: 
This is DeamonSet running on each node/host in kubernetes cluster. It's responsible to query all the parameters from node such as information about processes, docker containers, kubernetes objects. Probe compiles the single report based after querying.


#### Weave scope app: 

This is responsible for pulling all the reports from all the probes present in cluster and creating a single report from all the reports pulled as well as rendering final report on UI.

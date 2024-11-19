capability provider defines hosts (through auto scaling groups and launch templates in case of EC2)
task definition is like docker compose file
task is like the container set on a host
service is 

docker swarm: node, service, task, container

k8s: node, pod, container

ecs: cluster, task, container

```
cluster 1-m service
cluster 1-m task
cluster 1-m schedule rule
cluster 1-m capability provider

service 1-m task
schedule rule 1-m task

task m-1 task definition

task definition 1-m container
```
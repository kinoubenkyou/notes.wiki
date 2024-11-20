EC2 launch-template specifies

- 1 AMI (OS-architecture)
- 1 instance type (CPU, memory)
- 1 subnet
- 1 key pair
- security groups
- EBS volumes

EC2 auto-scaling-group specifies
- 1 launch-template
- 1 VPC
- subnets
- desired capa
- scaling min, max capa
- min, max replacement %

Task-definition specifies

- 1 OS-architecture
- CPU size
- memory size
- containers' specs
  - image
  - port, protocol, app protocol
  - CPU
  - GPU
  - memore hard, soft limit
  - env variables
  - entry point
  - command
  - working dir

Cluster specifies

- the default capacity provider specs
  - 1 auto-scaling-group

Run task specifies

- 1 cluster
- capacity providers' spec
  - capacity provider
  - base
  - weight
- 1 task definition
- desirded task
- min running tasks %
- max running tasks %
ECS runs through clusters. A cluster:

- has many services
- has many tasks
- selects Fargate and/or EC2 as the infrastructure
- has many capacity providers

Services automatically start tasks to maintain a number of desired tasks (good for web app). Clusters can also start tasks without a service (good for one-time job).

A service/task selects a task definition to run. A task definition:

- selects Fargate and/or EC2 as the launch type
- selects an OS-architecture, CPU and memory
- selects network mode
- has many containers. A container:
  - selects image url
  - selects a host port, a container port and a protocol
  - has many environment variables

An EC2-type capacity providers (of a same cluster) is an unique auto scaling group.

An auto scaling group automatically launches EC2 instances to maintain a number of desired capacity.

An auto scaling group selects a launch template to launch EC2 instances. A launch template:

- selects an AMI (OS-architecture) and an instance type (CPU and memory)
- selects an IAM instance profile
- gets user data as a shell script

Tasks are automatically allocated to container instances based on the OS-architecture, CPU and memory. Container instances are EC2 instances automatically registered through auto scaling groups and capacity providers with requirements as followed:

- has ECS agents running
- has `/etc/ecs/ecs.config` with:
  - `ECS_CLUSTER=<cluster_name>`
  - `ECS_ENABLE_AWSLOGS_EXECUTIONROLE_OVERRIDE=true`

Caveats:

- User data script as followed to configurate `/etc/ecs/ecs.config`

```shell
#!/bin/bash
cat <<'EOF' >> /etc/ecs/ecs.config
ECS_CLUSTER=<cluster-name>
ECS_ENABLE_AWSLOGS_EXECUTIONROLE_OVERRIDE=true
EOF
```

- Launch template IAM instance profile requires `AmazonEC2ContainerServiceforEC2Role` policy to run ECS agents and pull ECR images.
- Launch template AMI must be ecs-optimized to run ECS agents.
- Task execution role requires `ssm:GetParameters` permission to access System Manager Parameter Store.
- `awsvpc` network mode doesn't allow specifying host ports, thus no access through host (select `bridge` instead for host ports).
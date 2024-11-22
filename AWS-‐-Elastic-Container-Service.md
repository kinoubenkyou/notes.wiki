ECS runs through clusters. A cluster:

- has many services
- has many tasks
- selects Fargate and/or EC2 as the infrastructure
- has many capacity providers

A service automatically starts tasks to maintain a number of desired tasks (good for web app).

Cluster can also start tasks without a service (good for one-time job).

A service/task selects a task definition to run. A task definition:

- selects Fargate and/or EC2 as the launch type
- selects OS-architecture, CPU, memory
- selects network mode
- has many containers

A container:

- selects image url
- selects host port, container port, protocol
- has many environment variables

An EC2 capacity providers (of a same cluster) has an unique EC2 auto scaling group.

Caveats:

- ec2 launch template role (TODO)
- ec2 launch template user data (TODO)
- Task execution role needs permission to `getParameters` permission to access System Manager Parameter Store.
- `awsvpc` network mode doesn't allow specifying host ports, thus no access through host (select `bridge` instead for host ports).
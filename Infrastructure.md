The application is deployed to [AWS](https://aws.amazon.com/) and is managed using [Terraform](https://www.terraform.io/).

# AWS

![Infrastructure drawio](https://github.com/user-attachments/assets/715d46e7-737e-481d-b57c-3147f0f12c66)

## VPC
All running instances are placed in a [VPC](../blob/main/infra/vpc) which is split into:
 - `Private Subnet` - Isolated from public access, but instances within can communicate with each other
 - `Public Subnet` - Accessible to the public and also has access to the `Private Subnet`

The domain apps are in the `private` subnet while the gateway app is in the `public` subnet. This means no one but the gateway app can access the domain services. One benefit of this structure for me is that it simplifies the authentication pattern required as roles/claims don't need to be issued for these private apps.

### Security groups
The [access rules](../blob/main/infra/vpc/security_groups.tf) are below. Note that access between groups is only over the specific port that is required, not all ports.
 - `Private` - private domain apps
   - **Accessible by:** `Private`, `PrivateAccess`
   - **Access to:** `Private`
 - `PrivateAccess` - for something in `public` that needs access to `private`
   - **Accessible by:** None
   - **Access To:** `Private`
 - `Public` - gateway app
     - **Accessible by:** `LoadBalancer`
     - **Access To:** None
 - `LoadBalancer` - handles traffic to the gateway
     - **Accessible by:** Internet (over ports 80 or 443)
     - **Access To:** `Public`

## Load Balancer
The [load balancer](../blob/main/infra/load_balancer) is the entry point to the application. It only accepts HTTPS traffic so the encryption/decryption overhead is offloaded here and downstream HTTP is used. It also has a health check that will ping the gateway app to ensure it is active.

## Elastic Container Service
All apps have their own `Dockerfile` which are built in the [CD pipeline](../blob/main/.github/workflows/cd-release.yml) upon a release. ECS will then pick up these as [task definitions](../blob/main/infra/ecs_cluster/task_definitions.tf) and deploy them as [services](../blob/main/infra/ecs_cluster/services.tf).

---

# Terraform

To build the infrastructure in a cloud service, from the corresponding [infra](../blob/main/infra/) directory, run the following command

```shell
terraform apply
```

Currently there is only AWS infrastructure defined: [infra/aws](../blob/main/infra/aws/)

## ENV variables
In order to run `terraform`, the variables in [variables.tf](../blob/main/infra/variables.tf#L94) must be defined as environment variables. Note that they must be prefixed with `TF_VAR_` in order for `terraform` to recgonize them.
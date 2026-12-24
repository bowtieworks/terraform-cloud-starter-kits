# Deploying Bowtie Controllers in AWS Using Terraform

This repository provides a solution for deploying a high-availability cluster of Bowtie controllers in AWS using Terraform. You can use it either as a "1-click" deployment option by replacing the variables listed, or as a reference guide for the infrastructure needed to support Bowtie controllers in AWS.

## Deployment Components

- AWS infrastructure (VPC, subnets, security groups)
- EC2 controller instances
- Elastic IP addresses
- Route53 DNS records (optional)
- Bowtie site configuration

## Deployment Steps

1. Clone this repository

2. Configure `terraform.tfvars` with:
   - AWS authentication
   - AWS resource group information 
   - Network details 
   - See [examples](./examples/) for sample tfvar files that cover various deployment types

3. Set required environment variables:
   - Bowtie Username (for API authentication)
   - Bowtie Password (for API authentication)

4. Initialize, validate, and deploy:
   - Run `terraform init` to prepare the environment
   - Run `terraform plan` to validate the expected deployment
   - Run `terraform apply` to deploy

## Deployment Options

### Fresh Deployment

For a new deployment in a new VPC:

```hcl
create_vpc = true
vpc_name = "bowtie-prod"
controller_count = 2
create_eips = true
```

### Using Existing Infrastructure

To deploy within existing AWS infrastructure:

```hcl
create_vpc = false
vpc_id = "vpc-12345abcdef"
create_subnets = false
subnet_id = "subnet-12345abcdef"
create_security_group = false
security_group_id = "sg-12345abcdef"
```

### Using Existing Elastic IPs

If you already have Elastic IPs allocated:

```hcl
create_eips = false
eip_addresses = ["203.0.113.10", "203.0.113.11"]
```

### Adding DNS Entries

To automatically create DNS records in Route53:

```hcl
create_dns_records = true
route53_zone_id = "Z1234567890ABCD"
```

## High Availability Deployment

For high availability deployments:

```hcl
controller_count = 3  # Creates a 3-node cluster
```

In HA mode:
- The first Controller starts the cluster
- Each additional Controller asks the first one to let it join, and waits until you accept it
- All Controllers share the same site ID

### Accept the additional Controllers

Since version 26.12.003, someone with the Owner role has to accept each additional Controller. Until then it answers with an error (HTTP 502). A cluster that was first set up on an earlier version may still let new Controllers join without this step.

1. Find the new Controller's key fingerprint. It is written to the Controller's log about once a minute while it waits: `journalctl --unit bowtie-server`.
2. Sign in to the first Controller, open **Devices**, and accept the request with the same fingerprint.

You can also accept it with Terraform:

```hcl
resource "bowtie_controller_approval" "c1" {
  public_key_fingerprint = "<fingerprint from the log>"
}
```

## Updates

Controllers update themselves. When a newer image is published, Terraform leaves the Controllers that are already running alone and uses the new image only for the ones it creates.

If your configuration sets `instance_type` to an older type such as `t2.large`, change it to a [Nitro](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) type such as `m5.large`. Current images do not start on the older types. Changing the type stops and starts every Controller at the same time, so plan for a short outage.

## Cloud-Init Configuration

The deployment uses cloud-init to configure the controllers at boot time. This configuration includes:

- Setting the hostname and FQDN
- Configuring the site ID and sync key
- Setting up the admin user
- Configuring SSH access
- (Optionally) Setting up SSO integration

`admin_password_hash` must start with `$argon2i$` or `$bcrypt$`. For a bcrypt hash such as `$2b$10$...`, write `$bcrypt$2b$10$...`. With any other format the Controller starts without an admin user.

It's recommended to use [our cloud-init generation script](https://github.com/bowtieworks/cloud-init-gen) to generate the information needed in order to fully seed the deployment.

Reach out to taylor@bowtie.works if you have any questions.
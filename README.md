# Building a Three-Tier AWS Architecture with Terraform

I recently completed a DevOps training assignment that strengthened my understanding of cloud architecture, Infrastructure as Code, and AWS networking. The goal was to use Terraform to provision a secure and scalable three-tier architecture instead of configuring resources manually through the AWS Management Console.

This exercise gave me hands-on experience translating an architecture design into reusable, version-controlled code. By defining the infrastructure in Terraform, I learned how to create consistent AWS environments, review changes before deployment, and remove resources cleanly when they are no longer needed.

## The Assignment

The project involved building an AWS environment around a `10.0.0.0/16` VPC distributed across two Availability Zones in the `us-east-1` region. I created six subnets to represent the web, application, and database tiers. The web tier consists of public subnets that can communicate with the internet, while the application and database tiers are separated into private subnets.

I also provisioned an Internet Gateway for public network access, a NAT Gateway for outbound connectivity from private subnets, route tables, Elastic IP addressing, security groups, and EC2 instances. The bastion server and web server are placed in the public tier, while the application and database servers remain in private subnets.

The four EC2 instances use Ubuntu 24.04 AMIs dynamically discovered through an AWS AMI data source. Each instance uses the `ThreeTier-Key` SSH key pair by default, and the infrastructure is deployed in the `us-east-1` region through the AWS provider.

## The Impact of the Project

This assignment demonstrated that Infrastructure as Code is more than a convenient way to launch cloud resources. It creates a repeatable process that improves consistency, collaboration, and accountability. Instead of relying on undocumented manual configurations, the architecture can be reviewed, shared, versioned, and reproduced.

Separating the infrastructure into public and private tiers also showed me why network segmentation is important. Public resources should expose only the services that are required, while application and database resources should remain protected from direct internet access. Security groups strengthen this design by defining traffic boundaries between tiers.

The web tier allows HTTP and SSH traffic, the application tier accepts traffic from the web tier on SSH and application port `8080`, and the database tier accepts MySQL traffic on port `3306` from the application tier. This tiered approach helped me understand the principle of least privilege and how security controls should be applied at every network boundary.

Although the assignment used `t3.micro` instances for cost-effective training, the Terraform structure provides a foundation that can later be improved with load balancing, Auto Scaling, private database services, remote Terraform state, and automated CI/CD pipelines.

## Lessons Learned

The assignment taught me that cloud infrastructure requires careful planning before deployment. Choosing CIDR ranges, assigning subnets to Availability Zones, defining routes, and controlling traffic between resources all influence whether an architecture is reliable and secure.

I gained practical experience with VPC design, public and private routing, Internet and NAT Gateways, subnet associations, security groups, EC2 provisioning, and AWS AMI selection. I also learned the importance of resource dependencies. For example, the NAT Gateway depends on the Internet Gateway, and route tables must be associated with the correct subnets.

Working with Terraform also helped me understand the infrastructure lifecycle. Commands such as `terraform init`, `terraform plan`, `terraform apply`, and `terraform destroy` provide a clear and predictable workflow. The plan step is particularly valuable because it allows changes to be examined before AWS resources are created or modified.

Another key lesson was that secure defaults matter. The current web security group permits SSH from the internet for learning and access purposes, but a production environment should restrict SSH to trusted corporate or administration IP addresses. The project also reinforced the importance of protecting Terraform state and keeping credentials outside the source code.

## Challenges and Growth

This exercise required me to think beyond individual resources and understand how they work together. A VPC, subnet, route table, or security group may appear simple in isolation, but each component has to align correctly for traffic to flow as intended.

I learned to verify CIDR ranges, Availability Zones, routing paths, and security group relationships rather than assuming that resource creation alone means the infrastructure is ready. This troubleshooting mindset is an essential DevOps skill because infrastructure failures often occur at the boundaries between services.

The project also made me more comfortable reading Terraform code, managing variables, resolving resource references, and validating a configuration. It has given me greater confidence to approach cloud deployments as controlled engineering processes rather than one-off manual tasks.

## Next Steps

The architecture can be developed further by adding an Application Load Balancer for the web tier, Auto Scaling groups for availability, a managed database service, HTTPS certificates, and private access for administrative operations. Storing Terraform state remotely and introducing approval-based CI/CD workflows would also make the project more suitable for a team environment.

The next stage of my learning is to apply these concepts in automated pipelines and combine Infrastructure as Code with monitoring, logging, policy checks, secret management, and disaster recovery.

## Conclusion

Completing this Terraform assignment strengthened my understanding of AWS networking and the practical role of DevOps in building secure, repeatable infrastructure. It was a valuable step in moving from using cloud services individually to designing how they interact as an architecture.

Most importantly, it reinforced a key DevOps principle: infrastructure should be intentional, documented, reviewable, automated, and easy to reproduce.

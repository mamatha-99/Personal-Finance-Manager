# Personal-Finance-Manager
Firefly Personal Finance Manager Deployment on AWS

**Project Details**

**Overview**

The Firefly Personal Finance project focuses on deploying a powerful, open-source budgeting
and personal finance management application using AWS cloud infrastructure. The primary
goal is to build a self-hosted, cloud-accessible version of Firefly III that users can securely
access from anywhere, anytime, without depending on third-party finance platforms that collect
user data or charge subscriptions.

By using Docker containers, Amazon EC2, and S3 for backups, this deployment ensures both
scalability and data durability. It mirrors production-grade infrastructure practices—such as
running in a Virtual Private Cloud (VPC), managing internet routing through IGWs and route
tables, and using static IPs to maintain consistency in access. The resulting application allows
individuals or small teams to gain full control over their financial data, including the ability to
export, back up, and restore it as needed—all on secure and customizable infrastructure.

**Problem Statement**

Managing personal and organizational budgets in a secure, transparent, and cost-effective way is
a common challenge.
Many popular financial tools (like Mint, YNAB, or other SaaS platforms) come with significant
drawbacks:

• Recurring subscription costs that grow over time
• Lack of transparency over where and how your financial data is stored
• Vendor lock-in, making it difficult to export or migrate data

For users who value privacy, data ownership, and flexibility, there’s a need for a cloud-
deployed, self-managed solution that offers:

• Web-based access across devices
• Secure data storage and encrypted backups
• Customizability and open-source freedom

This project addresses that need by hosting Firefly III on AWS using best practices for
deployment, availability, and backups—empowering users to take control of their financial
software without relying on third parties.

**AWS Services Used**

The following AWS services were chosen based on their reliability, security, and suitability for
hosting a Dockerized web application:

**Amazon EC2:**
• Provides resizable compute capacity in the cloud. It was used to host the Docker
containers running Firefly III and MariaDB.
• EC2 allows easy remote access, scalability, and flexibility in managing the instance
lifecycle.

**Amazon VPC:**
• A logically isolated network environment that enables control over networking, IP
ranges, and route tables.
• It offers enhanced security and traffic routing within the cloud.

**Public Subnets:**
• Deployed in two availability zones (us-east-2a and us-east-2b) to increase availability and
redundancy.
• These subnets allow internet access to the EC2 instances.

**Internet Gateway (IGW):**
• Attached to the VPC to allow outbound traffic to and inbound traffic from the internet.
• This enables remote SSH access and public availability of the Firefly application.

**Route Table:**
• Configured with routes to the local VPC and a default route (0.0.0.0/0) through the
Internet Gateway.
• It ensures proper traffic flow for public access.

**Amazon S3:**
• Used to back up uploaded files and database dumps.
• It provides high durability, versioning, encryption, and lifecycle rules to manage cost and
retention policies efficiently.

**Elastic IP:**
• A static IP address that remains constant even when the EC2 instance is stopped or
restarted.
• It simplifies access to the application via a fixed URL or DNS.

**Implementation**

Step 1: Create a custom VPC and Subnets
- Go to VPC Dashboard → Create VPC with CIDR block ‘172.31.0.0/16’
- Create two public subnets: one in ‘us-east-2a' and another in ‘us-east-2b'
- Allocate subnet CIDRs like ‘172.31.0.0/20’ and ‘172.31.16.0/20’
  
Step 2: Configure Internet Access
- Create an Internet Gateway (IGW) and attach it to the VPC
- Create a Route Table and add route ‘0.0.0.0/0’ → IGW
- Associate both subnets with this route table
  
Step 3: Launch EC2 Instance
- Go to EC2 → Launch Instance (Amazon Linux 2)
- Add to one of the public subnets, enable auto-assign public IP
- Assign a Security Group allowing SSH (port 22) and HTTP (port 80)
- Attach Elastic IP for static access
  
Step 4: SSH into EC2 & Install Docker
```bash
ssh -i ~/path/to/key.pem ec2-user@<Public-IP>
sudo yum update -y
sudo yum install -y docker git
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```
Step 5: Install Docker Compose
```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-
$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
Step 6: Deploy Firefly Using Docker
```bash
git clone https://github.com/mamatha-99/firefly-budget.git
cd firefly-budget
cp .env.example .env # Modify DB credentials and APP_KEY as needed
docker-compose up -d
```
Step 7: Set Laravel Key and Permissions
```bash
docker exec -it firefly_iii_core php artisan key:generate
docker exec -u root firefly_iii_core chown -R www-data:www-data /var/www/html/storage
/var/www/html/bootstrap/cache
```
Step 8: Configure S3 Backup (on EC2)
```bash
aws configure # Use IAM Role or access keys with S3 permissions
echo ‘aws s3 cp /path/to/backup.sql s3://firefly-backups/’ > firefly_backup.sh
chmod +x firefly_backup.sh
crontab -e # Add: 0 2 * * * /home/ec2-user/firefly_backup.sh
```

**Challenges and Solutions**

• Docker Container Conflict – Initial deployment failed due to port 80 already in use. Solution:
Identified and removed existing containers.
• MariaDB Restart Loop – Container restarted repeatedly due to missing root password.
Solution: Set MARIADB_ROOT_PASSWORD in environment variables.
• Application Key Missing – Laravel app failed due to missing encryption key. Solution: Ran
‘php artisan key:generate’ inside the container.
• File Permission Denied – Key generation failed without sudo permissions. Solution: Used root
user or adjusted file permissions.

**Conclusion**

The successful deployment of Firefly Personal Finance Manager on AWS showcases how open-
source apps can be containerized and securely hosted in the cloud with minimal cost. This
experience strengthened understanding of core AWS services like EC2, VPC, S3, and Docker.
We also learned best practices for secure backups, resource isolation, and infrastructure design.

**Key Takeaways:**

This project provided our team with a comprehensive, hands-on experience in deploying a real-
world, open-source budgeting application—Firefly III—on AWS. By leveraging
containerization through Docker and cloud services such as Amazon EC2, S3, VPC, and
Elastic IP, we successfully built a secure, scalable, and accessible personal finance
management platform.
Throughout the project, we learned how to design and configure cloud architecture using VPCs,
subnets, route tables, and internet gateways. We also gained valuable experience orchestrating
containers using Docker Compose and managing automated backups with Amazon S3.

**Reflection:**

This experience significantly deepened our understanding of cloud computing, especially in
areas such as infrastructure provisioning, network design, and system automation.
We became more proficient at deploying containerized applications, resolving permission and
configuration issues, and ensuring data durability through regular backups.
Ultimately, this project not only enhanced our technical capabilities but also prepared us to
confidently design, deploy, and manage cloud-native applications in collaborative, production-
ready environments.

**References:**

1. https://github.com/firefly-iii/firefly-iii-docker
2. https://docs.aws.amazon.com/ec2/
3. https://docs.aws.amazon.com/vpc/
4. https://docs.aws.amazon.com/s3/
5. https://docs.docker.com/
6. https://docs.docker.com/compose/
7. https://laravel.com/docs/artisan
8. https://docs.aws.amazon.com/cli/
9. https://man7.org/linux/man-pages/man5/crontab.5.html
10. https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html

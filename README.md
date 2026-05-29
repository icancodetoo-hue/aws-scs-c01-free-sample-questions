# AWS Certified Security - Specialty (SCS-C01) Free Sample Questions

Prepare for the **AWS Certified Security - Specialty** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/aws/aws-certified-security-specialty/).*

## Sample Questions

### Question 1

A company that builds document management systems recently performed a security review of its application on AWS. The review showed that uploads of documents through signed URLs into Amazon S3 could occur in the application without encryption in transit. A security engineer must implement a solution that prevents uploads that are not encrypted in transit.

Which solution will meet this requirement?

- A) Ensure that all client implementations are using HTTPS to upload documents into the application
- B) Configure the s3-bucket-ssl-requests-only managed rule in AWS Config
- C) Add an S3 bucket policy that denies all S3 actions for condition “aws:secureTransport”: “false”
- D) Add an S3 bucket ACL with a grantee of AllUsers, a permission of WRITE, and a condition of secureTransport

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Add an S3 bucket policy that denies all S3 actions for condition “aws:secureTransport”: “false”**
</details>

---

### Question 2

A security engineer recently rotated all IAM access keys in an AWS account. The security engineer then configured AWS Config and enabled the following AWS
Config managed rules; mfa-enabled-for-iam-console-access, iam-user-mfa-enabled, access-key-rotated, and iam-user-unused-credentials-check.
The security engineer notices that all resources are displaying as noncompliant after the IAM GenerateCredentialReport API operation is invoked.
What could be the reason for the noncompliant status?

- A) The IAM credential report was generated within the past 4 hours
- B) The security engineer does not have the GenerateCredentialReport permission
- C) The security engineer does not have the GetCredentialReport permission
- D) The AWS Config rules have a MaximumExecutionFrequency value of 24 hours

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The IAM credential report was generated within the past 4 hours**
</details>

---

### Question 3

A company uses user data scripts that contain sensitive information to bootstrap Amazon EC2 instances. A Security Engineer discovers that this sensitive information is viewable by people who should not have access to it.
What is the MOST secure way to protect the sensitive information used to bootstrap the instances?

- A) Store the scripts in the AMI and encrypt the sensitive data using AWS KMS Use the instance role profile to control access to the KMS keys needed to decrypt the data
- B) Store the sensitive data in AWS Systems Manager Parameter Store using the encrypted string parameter and assign the GetParameters permission to the EC2 instance role
- C) Externalize the bootstrap scripts in Amazon S3 and encrypt them using AWS KMS. Remove the scripts from the instance and clear the logs after the instance is configured
- D) Block user access of the EC2 instance's metadata service using IAM policies. Remove all scripts and clear the logs after execution

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Store the sensitive data in AWS Systems Manager Parameter Store using the encrypted string parameter and assign the GetParameters permission to the EC2 instance role**
</details>

---

### Question 4

A company requires deep packet inspection on encrypted traffic to its web servers in its VPC.

Which solution will meet this requirement?

- A) Decrypt traffic by using an Application Load Balancer (ALB) that is configured for TLS termination. Configure the ALB to send the traffic to an AWS Network Firewall endpoint for the deep packet inspection
- B) Decrypt traffic by using a Network Load Balancer (NLB) that is configured for TLS termination. Configure the NLB to send the traffic to an AWS Network Firewall endpoint for the deep packet inspection
- C) Decrypt traffic by using an Application Load Balancer (ALB) that is configured for TLS termination. Configure the ALB to send the traffic to an AWS WAF endpoint for the deep packet inspection
- D) Decrypt traffic by using a Network Load Balancer (NLB) that is configured for TLS termination. Configure the NLB to send the traffic to an AWS WAF endpoint for the deep packet inspection

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Decrypt traffic by using a Network Load Balancer (NLB) that is configured for TLS termination. Configure the NLB to send the traffic to an AWS Network Firewall endpoint for the deep packet inspection**
</details>

---

### Question 5

The Security Engineer has discovered that a new application that deals with highly sensitive data is storing Amazon S3 objects with the following key pattern, which itself contains highly sensitive data.
Pattern:
"randomID_datestamp_PII.csv"
Example:
"1234567_12302017_000-00-0000 csv"
The bucket where these objects are being stored is using server-side encryption (SSE).
Which solution is the most secure and cost-effective option to protect the sensitive data?

- A) Remove the sensitive data from the object name, and store the sensitive data using S3 user-defined metadata
- B) Add an S3 bucket policy that denies the action s3:GetObject
- C) Use a random and unique S3 object key, and create an S3 metadata index in Amazon DynamoDB using client-side encrypted attributes
- D) Store all sensitive objects in Binary Large Objects (BLOBS) in an encrypted Amazon RDS instance

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Use a random and unique S3 object key, and create an S3 metadata index in Amazon DynamoDB using client-side encrypted attributes**
</details>

---

### Question 6

A company is implementing new compliance requirements to meet customer needs. According to the new requirements, the company must not use any Amazon RDS DB instances or DB clusters that lack encryption of the underlying storage. The company needs a solution that will generate an email alert when an unencrypted DB instance or DB cluster is created. The solution also must terminate the unencrypted DB instance or DB cluster.

Which solution will meet these requirements in the MOST operationally efficient manner?

- A) Create an AWS Config managed rule to detect unencrypted RDS storage. Configure an automatic remediation action to publish messages to an Amazon Simple Notification Service (Amazon SNS) topic that includes an AWS Lambda function and an email delivery target as subscribers. Configure the Lambda function to delete the unencrypted resource
- B) Create an AWS Config managed rule to detect unencrypted RDS storage. Configure a manual remediation action to invoke an AWS Lambda function. Configure the Lambda function to publish messages to an Amazon Simple Notification Service (Amazon SNS) topic and to delete the unencrypted resource
- C) Create an Amazon EventBridge rule that evaluates RDS event patterns and is initiated by the creation of DB instances or DB clusters. Configure the rule to publish messages to an Amazon Simple Notification Service (Amazon SNS) topic that includes an AWS Lambda function and an email delivery target as subscribers. Configure the Lambda function to delete the unencrypted resource
- D) Create an Amazon EventBridge rule that evaluates RDS event patterns and is initiated by the creation of DB instances or DB clusters. Configure the rule to invoke an AWS Lambda function. Configure the Lambda function to publish messages to an Amazon Simple Notification Service (Amazon SNS) topic and to delete the unencrypted resource

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create an AWS Config managed rule to detect unencrypted RDS storage. Configure an automatic remediation action to publish messages to an Amazon Simple Notification Service (Amazon SNS) topic that includes an AWS Lambda function and an email delivery target as subscribers. Configure the Lambda function to delete the unencrypted resource**
</details>

---

### Question 7

A company’s security engineer is configuring AWS Single Sign-On (AWS SSO) to give employees the ability to access multiple AWS accounts that are part of an organization in AWS Organizations. Persistent network connectivity exists between the organization's management account where AWS SSO is configured and an existing on-premises Active Directory instance. The security engineer wants to enable employee authentication by using the existing on-premises Active Directory instance.

What is the MOST operationally efficient solution that meets these requirements?

- A) Deploy the default AWS SSO user directory. Establish a two-way trust relationship between AWS SSO and the existing Active Directory instance
- B) Deploy an AWS managed Active Directory instance in the organization's management account. Establish a two-way trust relationship with the existing Active Directory instance
- C) Deploy a self-managed Active Directory instance in the organization's management account. Establish a two-way trust relationship with the existing Active Directory instance
- D) Deploy an AWS managed Active Directory instance in the organization's management account. Establish a one-way trust relationship with the existing Active Directory instance

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Deploy an AWS managed Active Directory instance in the organization's management account. Establish a two-way trust relationship with the existing Active Directory instance**
</details>

---

### Question 8

A DevOps team is planning to deploy a containerized application on Amazon Elastic Container Service (Amazon ECS). The team will use an Application Load Balancer (ALB) to distribute the incoming traffic for the ECS application. A security engineer needs to terminate the TLS traffic at the ALB to ensure security of data in transit.

Which solutions can the security engineer use to create a certificate and deploy the certificate at the ALB to meet these requirements? (Choose two.)

- A) Use TLS tools to create a certificate signing request (CSR). Get the CSR signed by a certificate authority (CA) to produce a certificate. Import the certificate into AWS Certificate Manager (ACM).
Specify the certificate for the TLS listener on the ALB
- B) Use AWS Certificate Manager (ACM) to request a certificate. Specify the certificate fort the TLS listener on the ALB
- C) Use AWS Key Management Service (AWS KMS) tools to create a certificate signing request (CSR). Get the CSR signed by a certificate authority (CA) to produce a certificate. Import the certificate into AWS Certificate Manager (ACM). Specify the certificate for the TLS listener on the ALB
- D) Configure automatic TLS support in the ECS cluster. Configure the ALB to pass the TLS connection to the containers in the cluster
- E) Generate a certificate while creating the ECS cluster. Import the certificate into AWS Certificate Manager (ACM). Specify the certificate for the TLS listener on the ALB

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use TLS tools to create a certificate signing request (CSR). Get the CSR signed by a certificate authority (CA) to produce a certificate. Import the certificate into AWS Certificate Manager (ACM).
Specify the certificate for the TLS listener on the ALB and B) Use AWS Certificate Manager (ACM) to request a certificate. Specify the certificate fort the TLS listener on the ALB**
</details>

---

### Question 9

A company's application team needs to host a MySQL database on AWS. According to the company's security policy, all data that is stored on AWS must be encrypted at rest. In addition, all cryptographic material must be compliant with FIPS 140-2 Level 3 validation.
The application team needs a solution that satisfies the company's security requirements and minimizes operational overhead.
Which solution will meet these requirements?

- A) Host the database on Amazon RDS. Use Amazon Elastic Block Store (Amazon EBS) for encryption. Use an AWS Key Management Service (AWS KMS) custom key store that is backed by AWS CloudHSM for key management
- B) Host the database on Amazon RDS. Use Amazon Elastic Block Store (Amazon EBS) for encryption. Use an AWS managed CMK in AWS Key Management Service (AWS KMS) for key management
- C) Host the database on an Amazon EC2 instance. Use Amazon Elastic Block Store (Amazon EBS) for encryption. Use a customer managed CMK in AWS Key Management Service (AWS KMS) for key management
- D) Host the database on an Amazon EC2 instance. Use Transparent Data Encryption (TDE) for encryption and key management

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Host the database on Amazon RDS. Use Amazon Elastic Block Store (Amazon EBS) for encryption. Use an AWS Key Management Service (AWS KMS) custom key store that is backed by AWS CloudHSM for key management**
</details>

---

### Question 10

For compliance reasons, a Security Engineer must produce a weekly report that lists any instance that does not have the latest approved patches applied. The
Engineer must also ensure that no system goes more than 30 days without the latest approved updates being applied.
What would be the MOST efficient way to achieve these goals?

- A) Use Amazon Inspector to determine which systems do not have the latest patches applied, and after 30 days, redeploy those instances with the latest AMI version
- B) Configure Amazon EC2 Systems Manager to report on instance patch compliance, and enforce updates during the defined maintenance windows
- C) Examine AWS CloudTrail logs to determine whether any instances have not restarted in the last 30 days, and redeploy those instances
- D) Update the AMIs with the latest approved patches, and redeploy each instance during the defined maintenance window

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Configure Amazon EC2 Systems Manager to report on instance patch compliance, and enforce updates during the defined maintenance windows**
</details>

---

### Question 11

A company needs to encrypt all of its data stored in Amazon S3. The company wants to use AWS Key Management Service (AWS KMS) to create and manage its encryption keys. The company's security policies require the ability to import the company's own key material for the keys, set an expiration date on the keys, and delete keys immediately, if needed.
How should a security engineer set up AWS KMS to meet these requirements?

- A) Configure AWS KMS and use a custom key store. Create a customer managed CMK with no key material. Import the company's keys and key material into the CMK
- B) Configure AWS KMS and use the default key store. Create an AWS managed CMK with no key material. Import the company's keys and key material into the CMK
- C) Configure AWS KMS and use the default key store. Create a customer managed CMK with no key material. Import the company's keys and key material into the CMK
- D) Configure AWS KMS and use a custom key store. Create an AWS managed CMK with no key material. Import the company's keys and key material into the CMK

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configure AWS KMS and use the default key store. Create a customer managed CMK with no key material. Import the company's keys and key material into the CMK**
</details>

---

### Question 12

While analyzing a company's security solution, a Security Engineer wants to secure the AWS account root user.
What should the Security Engineer do to provide the highest level of security for the account?

- A) Create a new IAM user that has administrator permissions in the AWS account. Delete the password for the AWS account root user
- B) Create a new IAM user that has administrator permissions in the AWS account. Modify the permissions for the existing IAM users
- C) Replace the access key for the AWS account root user. Delete the password for the AWS account root user
- D) Create a new IAM user that has administrator permissions in the AWS account. Enable multi-factor authentication for the AWS account root user

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Create a new IAM user that has administrator permissions in the AWS account. Enable multi-factor authentication for the AWS account root user**
</details>

---

### Question 13

An employee accidentally exposed an AWS access key and secret access key during a public presentation. The company Security Engineer immediately disabled the key.
How can the Engineer assess the impact of the key exposure and ensure that the credentials were not misused? (Choose two.)

- A) Analyze AWS CloudTrail for activity
- B) Analyze Amazon CloudWatch Logs for activity
- C) Download and analyze the IAM Use report from AWS Trusted Advisor
- D) Analyze the resource inventory in AWS Config for IAM user activity
- E) Download and analyze a credential report from IAM

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Analyze AWS CloudTrail for activity and E) Download and analyze a credential report from IAM**
</details>

---

### Question 14

Which of the following minimizes the potential attack surface for applications?

- A) Use security groups to provide stateful firewalls for Amazon EC2 instances at the hypervisor level
- B) Use network ACLs to provide stateful firewalls at the VPC level to prevent access to any specific AWS resource
- C) Use AWS Direct Connect for secure trusted connections between EC2 instances within private subnets
- D) Design network security in a single layer within the perimeter network (also known as DMZ, demilitarized zone, and screened subnet) to facilitate quicker responses to threats

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use security groups to provide stateful firewalls for Amazon EC2 instances at the hypervisor level**
</details>

---

### Question 15

A company is using AWS Systems Manager Session Manager to manage Amazon EC2 instances. A user is unable to connect to a new EC2 instance that runs Amazon Linux 2 in a private subnet in a newly created VPC. The user confirms that the new EC2 instance has the correct IAM instance profile attached.

What is the MOST likely root cause of the user’s inability to connect?

- A) The EC2 key pair on the instance is mismatched with the user’s key
- B) The EC2 instance security group is missing SSH port 22 for inbound traffic
- C) The EC2 instance is in a private VPC and is missing the ssmmessages endpoint
- D) Amazon Linux 2 does not have Systems Manager Agent preinstalled

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The EC2 instance is in a private VPC and is missing the ssmmessages endpoint**
</details>

---

### Question 16

A security team is implementing a centralized logging solution to meet requirements for auditing. The solution must be able to aggregate logs from Amazon
CloudWatch and AWS CloudTrail to an account that is controlled by the security team. This approach must be usable across the entire organization in AWS
Organizations.
Which solution meets these requirements in the MOST operationally efficient manner?

- A) In each AWS account, create an Amazon Kinesis Data Firehose delivery stream that has a destination of Amazon S3 in the security team's account. Create a subscription for each Amazon CloudWatch Logs log group in each AWS account to the Kinesis Data Firehose delivery stream in the same account. For the organization, create a CloudTrail trail that has a destination of Amazon S3
- B) In the security team's account, create an Amazon Kinesis Data Firehose delivery stream that has a destination of Amazon S3 in the same account. Create a subscription for each Amazon CloudWatch Logs log group in each AWS account to the Kinesis Data Firehose delivery stream in the security team's account. For each AWS account, create a CloudTrail trail that has a destination of Amazon S3
- C) In each AWS account, create an Amazon Kinesis data stream that has a destination of Amazon S3 in the security team's account. Create a subscription for each Amazon CloudWatch Logs log group in each AWS account to the Kinesis data stream in the same account. For the organization, create a CloudTrail trail that has a destination of Amazon S3
- D) In the security team's account, create an Amazon Kinesis data stream that has a destination of Amazon S3 in the same account. Create a subscription for each Amazon CloudWatch Logs log group in each AWS account to the Kinesis data stream in the security team's account. For each AWS account, create a CloudTrail trail that has a destination of Amazon S3

<details>
<summary>Click to reveal answer</summary>

**Answer: B) In the security team's account, create an Amazon Kinesis Data Firehose delivery stream that has a destination of Amazon S3 in the same account. Create a subscription for each Amazon CloudWatch Logs log group in each AWS account to the Kinesis Data Firehose delivery stream in the security team's account. For each AWS account, create a CloudTrail trail that has a destination of Amazon S3**
</details>

---

### Question 17

A company is designing the security architecture for a global latency-sensitive web application it plans to deploy to AWS. A security engineer needs to configure a highly available and secure two-tier architecture. The security design must include controls to prevent common attacks such as DDoS, cross-site scripting, and
SQL injection.
Which solution meets these requirements?

- A) Create an Application Load Balancer (ALB) that uses public subnets across multiple Availability Zones within a single Region. Point the ALB to an Auto Scaling group with Amazon EC2 instances in private subnets across multiple Availability Zones within the same Region. Create an Amazon CloudFront distribution that uses the ALB as its origin. Create appropriate AWS WAF ACLs and enable them on the CloudFront distribution
- B) Create an Application Load Balancer (ALB) that uses private subnets across multiple Availability Zones within a single Region. Point the ALB to an Auto Scaling group with Amazon EC2 instances in private subnets across multiple Availability Zones within the same Region. Create an Amazon CloudFront distribution that uses the ALB as its origin. Create appropriate AWS WAF ACLs and enable them on the CloudFront distribution
- C) Create an Application Load Balancer (ALB) that uses public subnets across multiple Availability Zones within a single Region. Point the ALB to an Auto Scaling group with Amazon EC2 instances in private subnets across multiple Availability Zones within the same Region. Create appropriate AWS WAF ACLs and enable them on the ALB
- D) Create an Application Load Balancer (ALB) that uses private subnets across multiple Availability Zones within a single Region. Point the ALB to an Auto Scaling group with Amazon EC2 instances in private subnets across multiple Availability Zones within the same Region. Create appropriate AWS WAF ACLs and enable them on the ALB

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create an Application Load Balancer (ALB) that uses public subnets across multiple Availability Zones within a single Region. Point the ALB to an Auto Scaling group with Amazon EC2 instances in private subnets across multiple Availability Zones within the same Region. Create an Amazon CloudFront distribution that uses the ALB as its origin. Create appropriate AWS WAF ACLs and enable them on the CloudFront distribution**
</details>

---

### Question 18

A company is developing an ecommerce application. The application uses Amazon EC2 instances and an Amazon RDS MySQL database. For compliance reasons, data must be secured in transit and at rest. The company needs a solution that minimizes operational overhead and minimizes cost.
Which solution meets these requirements?

- A) Use TLS certificates from AWS Certificate Manager (ACM) with an Application Load Balancer. Deploy self-signed certificates on the EC2 instances. Ensure that the database client software uses a TLS connection to Amazon RDS. Enable encryption of the RDS DB instance. Enable encryption on the Amazon Elastic Block Store (Amazon EBS) volumes that support the EC2 instances
- B) Use TLS certificates from a third-party vendor with an Application Load Balancer. Install the same certificates on the EC2 instances. Ensure that the database client software uses a TLS connection to Amazon RDS. Use AWS Secrets Manager for client-side encryption of application data
- C) Use AWS CloudHSM to generate TLS certificates for the EC2 instances. Install the TLS certificates on the EC2 instances. Ensure that the database client software uses a TLS connection to Amazon RDS. Use the encryption keys form CloudHSM for client-side encryption of application data
- D) Use Amazon CloudFront with AWS WAF. Send HTTP connections to the origin EC2 instances. Ensure that the database client software uses a TLS connection to Amazon RDS. Use AWS Key Management Service (AWS KMS) for client-side encryption of application data before the data is stored in the RDS database

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use TLS certificates from AWS Certificate Manager (ACM) with an Application Load Balancer. Deploy self-signed certificates on the EC2 instances. Ensure that the database client software uses a TLS connection to Amazon RDS. Enable encryption of the RDS DB instance. Enable encryption on the Amazon Elastic Block Store (Amazon EBS) volumes that support the EC2 instances**
</details>

---

### Question 19

A company is hosting a web application on Amazon EC2 instances behind an Application Load Balancer (ALB). The application has become the target of a DoS attack. Application logging shows that requests are coming from small number of client IP addresses, but the addresses change regularly.
The company needs to block the malicious traffic with a solution that requires the least amount of ongoing effort.
Which solution meets these requirements?

- A) Create an AWS WAF rate-based rule, and attach it to the ALB
- B) Update the security group that is attached to the ALB to block the attacking IP addresses
- C) Update the ALB subnet's network ACL to block the attacking client IP addresses
- D) Create a AWS WAF rate-based rule, and attach it to the security group of the EC2 instances

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Create an AWS WAF rate-based rule, and attach it to the ALB**
</details>

---

### Question 20

A company is using Amazon GuardDuty in its AWS environment. The company asks a security engineer to suspend GuardDuty.
Which combination of steps must the security engineer perform to meet this requirement? (Choose two.)

- A) Disable all optional data sources from all detectors in all regions
- B) Disassociate or delete all member accounts
- C) Disable all associated monitoring services
- D) Delete all existing findings
- E) Export all existing findings

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Disable all optional data sources from all detectors in all regions and B) Disassociate or delete all member accounts**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch SCS-C01 Practice Simulator**](https://mockingowl.com/exams/aws/aws-certified-security-specialty/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full SCS-C01 Exam**](https://mockingowl.com/exams/aws/aws-certified-security-specialty/)

---

*SCS-C01 practice test, AWS Security exam, SCS-C01 study guide, AWS Security Specialty cost, AWS security certification*

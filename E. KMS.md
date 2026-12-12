Part 1: AWS KMS Fundamentals (Q1–Q10)
Basic concepts and terminology.

What is AWS KMS?

Why do we use KMS in AWS?

What are the advantages of AWS KMS?

What is an Encryption Key?

What is a KMS Key?

What is a Customer Master Key (CMK)?

What is a KMS Key ID?

What is a Key Alias?

What is the difference between Key ID and Key Alias?

What are the different types of KMS Keys?

Part 2: KMS Key Types and Ownership (Q11–Q14)
Understanding who owns and manages encryption keys.

What is an AWS Managed Key?

What is a Customer Managed Key?

What is an AWS Owned Key?

What is the difference between AWS Managed Key and Customer Managed Key?

Part 3: KMS Key Rotation and Lifecycle (Q15–Q17)
Managing encryption keys throughout their lifecycle.

What is Key Rotation in KMS?

What is Automatic Key Rotation?

What is Manual Key Rotation?

Part 4: KMS Permissions and Access Control (Q18–Q20)
Understanding who can manage and use KMS keys.

What is Key Policy in KMS?

What is Key Administrator?

What is Key User?

Part 5: Encryption and Cryptography (Q21–Q29)
Understanding encryption methods and how KMS works internally.

What are the different types of encryption supported by AWS KMS?

What is Symmetric Encryption?

What is Asymmetric Encryption?

What is the difference between Symmetric and Asymmetric Encryption?

What is Envelope Encryption?

What is a Data Key?

What is the difference between KMS Key and Data Key?

What is GenerateDataKey in KMS?

What is Encrypt and Decrypt in KMS?

Part 6: KMS Policies and Grants (Q30–Q32)
Understanding different permission mechanisms.

What is a Key Policy?

What is a Grant in KMS?

What is the difference between Key Policy and IAM Policy?

Part 7: Advanced KMS Concepts (Q33–Q40)
Advanced key management and security concepts.

What is Multi-Region Key in KMS?

What is KMS Key Deletion?

What is the Key Deletion Waiting Period?

What is KMS Key Disable and Enable?

What is KMS Key State?

What is KMS CloudTrail Logging?

What is KMS Custom Key Store?

What is AWS CloudHSM?

Part 8: Scenario-Based KMS Questions (Q41–Q55)
Practical AWS implementation and troubleshooting.

Your company wants to encrypt sensitive data stored in S3. How will you use KMS?

Your EC2 application needs to encrypt and decrypt data. How will you provide KMS access?

A developer cannot decrypt an encrypted S3 object. How will you troubleshoot?

Your application is getting an Access Denied error while using KMS. How will you troubleshoot?

Your company wants to rotate encryption keys automatically. How will you configure it?

An employee leaves the company. How will you manage their KMS permissions?

Your KMS key was accidentally disabled. What will you do?

A KMS key is scheduled for deletion, but your application still needs it. What will you do?

How will you provide access to a KMS key to another AWS account?

Your company wants to encrypt an RDS database using KMS. How will you do it?

How will you encrypt EBS volumes using KMS?

How will you securely manage encryption keys in a production environment?

Your application needs to generate data keys for encryption. How will you implement this?

How will you monitor KMS key usage?

How will you audit who used or deleted a KMS key?

Part 9: Difference-Based Questions (Q56–Q60)
Important comparisons for interviews.

What is the difference between KMS and CloudHSM?

What is the difference between KMS and Secrets Manager?

What is the difference between KMS and AWS Certificate Manager?

What is the difference between Encryption at Rest and Encryption in Transit?

What is the difference between AWS Managed Keys and AWS Owned Keys?

Part 10: KMS Security and Advanced Scenarios (Q61–Q70)
Key protection, recovery, monitoring, and production security.

Can we export a KMS key?

Can we delete a KMS key immediately?

What happens if a KMS key is deleted?

What happens to encrypted data if the KMS key is disabled?

Can we use one KMS key across multiple AWS services?

What is the difference between KMS Key Rotation and Re-encryption?

How does Envelope Encryption work in AWS KMS?

How does AWS KMS integrate with CloudTrail?

How do you implement least privilege access for KMS?

How do you design a secure KMS key management strategy for a production environment?


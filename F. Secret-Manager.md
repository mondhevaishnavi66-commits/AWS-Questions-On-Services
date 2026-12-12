1. What is AWS Secrets Manager?
2. Why do we use AWS Secrets Manager?
3. What are the advantages of AWS Secrets Manager?
4. What is a Secret in AWS Secrets Manager?
5. What type of information can we store in Secrets Manager?
6. What is Secret Value?
7. What is Secret Name?
8. What is Secret ARN?
9. What is Secret Version?
10. What is Secret Version ID?
11. What is Secret Rotation?
12. What is Automatic Secret Rotation?
13. What is Manual Secret Rotation?
14. What is Secret Versioning?
15. What is the default recovery period for a deleted secret?
Part 2: Technical Questions
16. How does AWS Secrets Manager work?
17. How do you create a secret in AWS Secrets Manager?
18. How do you retrieve a secret from Secrets Manager?
19. What is the GetSecretValue API?
20. What is the CreateSecret API?
21. What is the PutSecretValue API?
22. What is the UpdateSecret API?
23. What is the DeleteSecret API?
24. What is the difference between GetSecretValue and DescribeSecret?
25. What is Secret Rotation Configuration?
26. What is a Rotation Lambda Function?
27. How does Automatic Secret Rotation work?
28. What are the different secret rotation strategies?
29. What is Single-User Rotation?
30. What is Alternating-User Rotation?
31. What are AWSCURRENT, AWSPREVIOUS, and AWSPENDING?
32. What is Secret Replication?
33. What is Cross-Region Secret Replication?
34. What is Secret Caching?
35. What is the Secrets Manager caching client?
Part 3: Scenario-Based Questions
36. Your application needs to store a database username and password. How will you use Secrets Manager?
37. Your application is retrieving an old secret value. How will you troubleshoot?
38. Your secret rotation is failing. How will you troubleshoot?
39. Your application is unable to retrieve a secret. How will you troubleshoot?
40. Your company wants to rotate database passwords automatically. How will you configure it?
41. Your application is still using an old password after secret rotation. What will you do?
42. A secret was accidentally deleted. How will you recover it?
43. Your company wants to store multiple API keys securely. How will you manage them?
44. Your application needs to retrieve secrets frequently. How will you optimize it?
45. Your company wants to replicate secrets into another AWS Region. How will you configure it?
46. How will you prevent unauthorized users from accessing production secrets?
47. Your application cannot connect to the database after secret rotation. How will you troubleshoot?
48. How will you manage secrets for Development, QA, and Production environments?
49. Your company wants to update a database password without manually changing application configuration. How will you implement it?
50. How will you manage secrets when an application is deployed on multiple EC2 instances?
Part 4: Advanced Questions
51. What happens internally when a secret is rotated?
52. What happens if a secret rotation Lambda function fails?
53. Can we rotate secrets without restarting an application?
54. Can multiple applications use the same secret?
55. Can we store JSON data in Secrets Manager?
56. Can we store multiple key-value pairs in a single secret?
57. Can we retrieve a previous version of a secret?
58. What happens when a secret is scheduled for deletion?
59. Can we delete a secret immediately?
60. What is the difference between Secret Rotation and Secret Versioning?
61. What is the difference between AWSCURRENT and AWSPREVIOUS?
62. What is the purpose of AWSPENDING?
63. How do you handle secret rotation in a production environment?
64. How do you reduce unnecessary API calls to Secrets Manager?
65. How do you reduce Secrets Manager costs?
66. What are the limitations of AWS Secrets Manager?
67. How do you troubleshoot secret retrieval failures?
68. How do you manage secret versions?
69. How do you design a secret management strategy for production?
70. What are the best practices for using AWS Secrets Manager in a production environment?

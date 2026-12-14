1. Linux Basics and Architecture
1. What is Linux, and why do we use it in DevOps?
2. What is a Kernel?
3. What is the difference between Linux and Unix?
4. What is the difference between an Operating System and a Kernel?
5. Explain Linux architecture.
6. What is a Shell? What are the different types of shells?
7. What happens internally when you execute a Linux command?
8. What are the different types of users in Linux?
9. What is the difference between Root User and Normal User?
10. What is the difference between Local User and System User?
2. Basic Linux Commands
11. What is the difference between ls, ll, and pwd?
12. What is the difference between cat, less, and more?
13. What is the difference between head and tail?
14. What is the difference between cp, mv, and rm?
15. What is the difference between find and locate?
16. How do you search for a particular word inside a file using grep?
17. How do you find a file in the Linux system?
18. How do you display the last 20 lines of a log file?
19. How do you monitor a log file continuously?
20. What is the difference between apt-get update and apt-get upgrade?
21. How do you install and uninstall packages in Ubuntu?
22. What is the difference between wget and curl?
3. User and Group Management
23. What is the difference between useradd and adduser?
24. How do you create a user with a home directory?
25. How do you modify an existing user?
26. How do you add a user to an existing group?
27. What is the difference between usermod -G and usermod -aG?
28. How do you create, rename, and delete a group?
29. What is the difference between Root User and Sudo User?
30. What is the purpose of /etc/passwd?
31. What is the difference between /etc/passwd and /etc/shadow?
32. What is the purpose of /etc/skel?
33. What happens when you delete a user using userdel?
34. How do you check which groups a user belongs to?
4. File Permissions and Ownership
35. What are Linux file permissions?
36. Explain read, write, and execute permissions.
37. What does permission 755 mean?
38. What does permission 777 mean, and why should we avoid it?
39. Explain the permission rwxr-xr--.
40. What is the difference between chmod and chown?
41. What is the difference between symbolic and numeric permissions?
42. How do you give read and write permissions to a group?
43. How do you change the owner and group of a file?
44. What is the difference between file permissions and directory permissions?
45. Why is execute permission required on a directory?
46. What is the purpose of umask?
5. File System and Important Directories
47. What are the different types of files in Linux?
48. What is the difference between a hard link and a soft link?
49. What is a symbolic link?
50. What is an inode in Linux?
51. What is the purpose of the /etc directory?
52. What is the purpose of the /var/log directory?
53. What is the difference between /home and /root?
54. What happens when an inode is full?
6. Vim Editor
55. What is Vim?
56. What are the different modes in Vim?
57. What is the difference between Insert Mode and Command Mode?
58. How do you save and exit a file in Vim?
59. What is the difference between :wq and :q!?
60. How do you delete, copy, and paste a line in Vim?
61. How do you search for a word inside a file using Vim?
7. Practical and Scenario-Based Questions
62. A user cannot edit a file even though they belong to the group. How will you troubleshoot it?
63. Your Linux server disk usage has reached 100%. How will you identify and resolve the issue?
64. You created a user using useradd, but the home directory was not created. Why?
65. You accidentally deleted a file using rm. Can you recover it?
66. A file should be accessible to a particular group but not to others. How will you configure permissions?
67. Your EC2 instance is running slowly due to high CPU utilization. How will you troubleshoot it?
68. You are unable to connect to an EC2 instance using SSH. What will you check?
69. Your application log file is continuously growing. How will you monitor it?
70. Your application is unable to access a particular file. How will you troubleshoot the permission issue?
71. You need to find and delete log files older than 7 days. Which command will you use?
72. A user is unable to execute a shell script. What will you check?
73. Your Linux server is showing high memory utilization. How will you investigate it?
74. A service is not working after a server reboot. How will you troubleshoot it?
8. Important Tricky Questions
75. What happens when you execute chmod 777 filename?
76. What happens when you execute rm -rf?
77. Can you delete a file without having write permission on the file?
78. Can a user access a directory without execute permission?
79. What is the difference between sudo -i and sudo su?
80. Why does Linux treat many resources as files?

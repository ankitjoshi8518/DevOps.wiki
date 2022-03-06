Web servers generally serve static content on the website like apache web server. While application servers serve dynamic content such like apache tomcat.

Installing Apache server:
yum install httpd
service httpd start
service httpd status
firewall-cmd --permanent --add-service=http  # allow http traffic through firewall

Log location: 
Access logs: /var/log/httpd/access_log
Error logs: /var/log/httpd/error_log

Configuration file: /etc/httpd/conf/httpd.conf 

![image](https://user-images.githubusercontent.com/51059319/156926540-81333384-22ea-4210-b858-a3cca23fd907.png)

![image](https://user-images.githubusercontent.com/51059319/156927850-4d57402c-6d7f-4af1-b6a1-254aeab0fedb.png)

![image](https://user-images.githubusercontent.com/51059319/156939200-10c19ea3-8472-4f5b-874f-712b6ccc8d43.png)





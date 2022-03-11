Asymmetric keys vs Symmetric keys

If you need to use SSH Keys to login to a linux system without using password from system1 to server1, create SSL certificate on system1 using ssh-keygen and it'll prompt for the path. This will generate keyfile and key.pub file. Copy contents of .pub file that you wish to use and add it to server1 at /home/username/.ssh/authorized_keys file. 

SSH to server using new rsa key generated- ssh -i "privatekeypath" username@ipaddr

Creating CSR file using Openssl utility:

sudo openssl req -newkey rsa:4096 -keyout app01.key -out app01.csr

req- to request new CSR
-keyout will generate a key to encrypt CSR 
-out will create CSR file

After the key creation is successful, it will ask for the password which is used to keep the private key secure.

Use below command to create Self signed certificate using openssl:

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout app01.key -out app01.crt

app01.key is the private key
app01.crt is the public key

SSL config for apache web server:
/etc/httpd/conf.d/ssl.conf .. once the certificate is available, specify the location for the certificate and key in this file

run the below command to see if you are using SSL certificate for the website:

echo | openssl s_client -showcerts -servername app01.com -connect app01:443 2>/dev/null | openssl x509 -inform pem



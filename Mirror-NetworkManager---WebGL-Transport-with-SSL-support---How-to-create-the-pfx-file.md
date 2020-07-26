These steps assume:

* You have shell access to a linux server. I have tested these steps on Centos 8
* You have a domain and have decided on a subdomain to host your unity game server
* You have successfully obtained a Let's Encrypt SSL certificate for this subdomain
* You have installed oppenssl installed on this computer

      cd /etc/letsencrypt/live/mysubdomain.mydomain.net
      openssl pkcs12 -export -out certificate.pfx -inkey privkey.pem -in cert.pem
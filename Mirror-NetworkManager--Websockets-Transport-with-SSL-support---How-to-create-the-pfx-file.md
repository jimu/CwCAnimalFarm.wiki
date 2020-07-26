
# Assumptions

* You have shell access to a linux server. I have tested these steps on Centos 8
* You have a domain and have decided on a subdomain to host your unity game server
* You have successfully obtained a Let's Encrypt SSL certificate for this subdomain
* You have oppenssl installed on this computer

      cd /etc/letsencrypt/live/mysubdomain.mydomain.net
      openssl pkcs12 -export -out certificate.pfx -inkey privkey.pem -in cert.pem

# Additional steps:
* You will enter a password for the pfx file. You will need to enter it into the Unity editor inspector's Mirror Websockets Transport component
* You will need to place this pfx file in a location readable by your unity server. The pfx file itself does not need to be accessible to unity at all
  - It is not used to generate builds
  - It is not used by your client builds at all
  - It does not need to be shared on a server  
It is used only by your server at runtime to certify your server as authentic to the domain the certificate is for.  Without this, player's web browsers will refuse to communicate with your server.

For example, you might configure your gameserver account as follows:

      U=mygameserver
      mkuser $U
      mkdir /home/$U/ssl /home/$U/build
      mv certificate.pfx /home/$U/ssl
      chown $U.$U -R /home/$U/ssl
      chmod 500 -R /home/$U/ssl

In unity you would enter:

![Mirror Websocket Transport Screenshot](https://www.jimu.net/images/pong/mirror_websocket_transport_screenshot.png)

Build your server:

![Mirror Websocket Transport Screenshot](https://www.jimu.net/images/pong/mirror_build_screenshot.png)
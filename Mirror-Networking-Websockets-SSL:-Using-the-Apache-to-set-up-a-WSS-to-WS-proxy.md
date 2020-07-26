    <IfModule mod_ssl.c>
    Listen 7777
    
    <VirtualHost *:7777>
        Options ExecCGI

        ServerName osaka.jimu.net
        ServerAdmin osaka@jimu.net
        ErrorLog  logs/osaka.jimu.net-error_log-wss
        CustomLog logs/osaka.jimu.net-access_log-wss common
    
        SSLCertificateFile /etc/letsencrypt/live/osaka.jimu.net/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/osaka.jimu.net/privkey.pem
        Include /etc/letsencrypt/options-ssl-apache.conf

        SSLEngine On
        SSLProxyEngine On
        ProxyPreserveHost On
        ProxyRequests Off
        ProxyPass / ws://localhost:7778 retry=0 keepalive=On
        ProxyPassReverse / ws://localhost:7778 retry=0
    </VirtualHost>
    </IfModule>
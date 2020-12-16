https://www.odoo.com/fr_FR/forum/aide-1/how-to-configure-a-multi-website-domain-site-126499

For domain or website entry
1. add entry of DSN into /etc/hosts
2. copy /etc/nginx/sites-available/odoo2 to odoo3 and create symbolic link to sites-enabled
3. Remove certbot related sections, and update server_name/website name
4. run certbot command from install script to register SSL certificate with new website
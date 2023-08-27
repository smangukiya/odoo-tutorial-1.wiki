Attempting to renew cert (<website name>) from /etc/letsencrypt/renewal/<website name>.conf produced an unexpected error: Failed authorization procedure. <website name> (http-01): urn:ietf:params:acme:error:unauthorized :: The client lacks sufficient authorization :: Invalid response from http://<website name>/.well-known/acme-challenge/nmK7Q85mLoxNTl2Pp_Rjr6PKcH3Yt1PPzipv6AxBJT0 [2a02:4780:1:276:0:1d0f:c3ab:2]: "<html>\r\n<head><title>404 Not Found</title></head>\r\n<body>\r\n<center><h1>404 Not Found</h1></center>\r\n<hr><center>openresty</cente". Skipping.
All renewal attempts failed. The following certs could not be renewed:
  /etc/letsencrypt/live/<website name>/fullchain.pem (failure)

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates below have not been saved.)

All renewal attempts failed. The following certs could not be renewed:
  /etc/letsencrypt/live/<website name>/fullchain.pem (failure)
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates above have not been saved.)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
1 renew failure(s), 0 parse failure(s)
IMPORTANT NOTES:
 - The following errors were reported by the server:

   Domain: <website name>
   Type:   unauthorized
   Detail: Invalid response from
   http://california.yourmedcart.com/.well-known/acme-challenge/nmK7Q85mLoxNTl2Pp_Rjr6PKcH3Yt1PPzipv6AxBJT0
   [2a02:4780:1:276:0:1d0f:c3ab:2]: "<html>\r\n<head><title>404 Not
   Found</title></head>\r\n<body>\r\n<center><h1>404 Not
   Found</h1></center>\r\n<hr><center>openresty</cente"




### SOLUTION
I deleted the AAAA (IPv6) record in my domain.


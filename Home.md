# Windows Certificate Authority and Certificate Utilities
The WinCertUtilities are a set of Windows batch files that facilitate the creation and conversion of certificates using [OpenSSL](http://slproweb.com/products/Win32OpenSSL.html) and [OpenSSH](http://sourceforge.net/projects/sshwindows/files/OpenSSH%20for%20Windows%20-%20Release/).

It includes:

1. A three-tier Certificate Authority that generates Root Certificate Authority and four Registration Authorities (Email, ServerTLS, ClientTLS, Software Signing).  For a great tutorial, check [here](http://pki-tutorial.readthedocs.org/en/latest/index.html#).  It contains a great deal of useful information about both the concepts and practical how-to's.

1. Several conversion utilities.

[Here is a great guide](https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs) for openssl commands to do key conversions.

***
## Table of Contents
1. Create 3 Tiered Certificate Authority (CA) including 4 default Registration Authorities(RAs)
1. Create a Certificate
1. Sign a Certificate
1. Certificate Chains
1. Certificate Revocation Lists
1. Using Your Certificate Structure for SSL (Apache)
1. Using Your Certificate Structure for SSL (Tomcat/Java)
1. A Little on Security
1. Some Useful Utilities
* **ConvertPassPrivatetoNoPassPrivate** - For removing the access password from your private certificate
* **ConvertSignedPKCS12(PFXfromKEY-CRT)** - To create a certificate package,pfx (including chain) useful for Windows systems

## Request your personal certificate
In order to obtain your personal SIGNET certificate which grants you access to the SLING infrastructure, you need to issue a request. You can do this by running the following script:

```
/make-request.sh -u -p -T 9999 your.email@provider 'Institution' 'Department' 'Full name'
```

The bash script `make-request.sh`  can be found in [link](https://raw.githubusercontent.com/laspp/fri-hpc/master/Certs/make-request.sh). You need to have curl and OpenSSL installed. After executing the script you should receive two files in your current folder:

```
FullName-YYYY-MM-DD.key
FullName-YYYY-MM-DD.csr  
```

Now you have successfully issued a request for your certificate. In a few days, you should receive an email with information on how to download your cert. The link in received the email should look like: `https://signet-ca.ijs.si:443/cgi-bin/pub/pki?cmd=getcert&key=XXXX&type=CERTIFICATE` where `XXXX` represents your certificate id.


Next, run the following command:
```
/make-request.sh -r XXXX -K FullName-YYYY-MM-DD.key
```
The script installs the CA certificate into `/tmp` and creates a browser-importable certificate file `FullName-YYYY-MM-DD.p12` with both the key and CA in a certificate chain. You can now import this certificate in your browser and use it to register into [FRI virtual organization](https://voms.sling.si:8443/voms/fri.vo.sling.si/home/login.action).


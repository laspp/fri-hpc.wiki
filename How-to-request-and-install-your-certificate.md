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

Now you have successfully issued a request for your certificate. In a few days, you should receive an email with information on how to download your cert. The link in received the email should look like: `https://signet-ca.ijs.si:443/cgi-bin/pub/pki?cmd=getcert&key=XXXX&type=CERTIFICATE` where `XXXX` represents your cert number.


Next, run the following command:
```
/make-request.sh -r XXXX -K FullName-YYYY-MM-DD.key
```
The script installs the CA certificate into `/tmp` and creates a browser-importable certificate file `FullName-YYYY-MM-DD.p12` with both the key and CA in a certificate chain. You can now import this certificate in your browser and use it to register into [FRI virtual organization](https://voms.sling.si:8443/voms/fri.vo.sling.si/home/login.action).

***
## Configure your system for submitting jobs to SLING infrastructure through ARC
First, you need to have the ARC client installed on your system. You can find the guides on how to install it on various systems [here](http://www.nordugrid.org/documents/arc-client-install.html).

Next, create the folder `.arc` in your home directory and copy both, your key and CA certificate file inside:
```
cd ~
mkdir .arc
cp /tmp/user.crt ~/.arc/usercert.pem
cp FullName-YYYY-MM-DD.key ~/.arc/userkey.pem
```

Change access rights for both files:
```
cd .arc
chmod 644 usercert.pem
chmod 400 userkey.pem
```

Create the folder `vomsdir` inside `.arc` and two configuration files `vomses` and `voms.sling.si.lsc`:

```
echo -n "\"fri.vo.sling.si\" \"voms.sling.si\" \"15003\" \"/C=SI/O=SiGNET/O=SLING/CN=voms.sling
.si\" \"fri.vo.sling.si\"
\"gen.vo.sling.si\" \"voms.sling.si\" \"15001\" \"/C=SI/O=SiGNET/O=SLING/CN=voms.sling.si\" \"gen.vo.sling.si\"
" > vomses

mkdir vomsdir
echo -n "/C=SI/O=SiGNET/O=SLING/CN=voms.sling.si
/C=SI/O=SiGNET/CN=SiGNET CA"
" > ./vomsdir/voms.sling.si.lsc

```
You can now try and create a proxy certificate to check if everything is working correctly:
```
arcproxy -S fri.vo.sling.si
```
Note that this will not work if you are not a member of [FRI virtual organization](https://voms.sling.si:8443/voms/fri.vo.sling.si/home/login.action).




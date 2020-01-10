## Configure your system for submitting jobs to SLING infrastructure through ARC
This guide is intended for Linux systems only. First, you need to have the ARC client installed on your system. You can find the guides on how to install it on various systems [here](http://www.nordugrid.org/documents/arc-client-install.html).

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
Note that the command will fail if you are not a member of [FRI virtual organization](https://voms.sling.si:8443/voms/fri.vo.sling.si/home/login.action).

***
## Submiting a job

# Installing dependencies

Required dependencies for CFAN are mono and development libraries of libcurl

```
sudo apt-get -y install mono-complete libcurl4-openssl-dev
```

You can also use `libcurl4-gnutls-dev` instead of `libcurl4-openssl-dev`.

# Installing certificates

Certificates needs to be imported into Mono's certificate store, mozroots can download and import trusted root certificates from Mozilla's LXR.

```
mozroots --import
```

You probably need to run this command as the same user you run CFAN with.

# Installing CFAN

Download the latest `cfan.exe` from https://github.com/trakos/CFAN/releases.

Now you can start CFAN

Option 1:
```
mono cfan.exe
```

Option 2 (requires binutils setup):
```
# Make cfan.exe executable (you only need to do this once)
chmod 755 cfan.exe
# Start cfan
./cfan.exe
```

More information on [[using the client|User guide]] is also available.

### Notes:
* On some systems CFAN might present an error/warning about not being able to set x locale modifiers. This can be fixed by running `LC_ALL=en_US.UTF-8 mono cfan.exe`*
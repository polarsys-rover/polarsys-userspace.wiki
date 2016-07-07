To build rover_mqtt natively, simply do:

    ./bootstrap && ./configure && make

To build for your favorite Yocto-based operating system:

```
$ source /opt/poky/2.1+snapshot/environment-setup-cortexa7hf-neon-vfpv4-poky-linux-gnueabi
$ ./bootstrap 
$ ./configure $CONFIGURE_FLAGS 
$ make
```

If you are using the zsh shell, you will have to use `setopt shwordsplit`.
To build rover_mqtt natively, simply do:

    ./bootstrap && ./configure && make

To build for your favorite Yocto-based operating system:

```
# Source the environment setup script
$ ./bootstrap 
$ ./configure $CONFIGURE_FLAGS 
$ make
```

If you are using the zsh shell, you will have to use `setopt shwordsplit`.
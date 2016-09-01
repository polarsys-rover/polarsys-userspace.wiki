Welcome to the polarsys-userspace wiki!
# Simulate Sensors
    ./rover_mqtt/src/rover_mqtt -help
# Simulate Camera
    $ ./camera-publish-simulated.sh
    Usage: ./camera-publish-simulated.sh DIR PERIOD
      -DIR should be a directory containing .jpg images.
      -PERIOD is the time in seconds to wait between each image.  If the
       sleep program in use is GNU sleep, this value can be a fraction of a second (e.g. 0.5).
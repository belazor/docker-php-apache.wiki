## Dockerised multi-PHP environment

I have collected & built a series of Docker images containing nearly every PHP version you would need in order to do most kinds of web development.

Using my command line shortcuts, you will be able to quickly switch between PHP versions, or even run multiple PHP versions simultaneously on different ports.

## Table of Contents

* [[1. Installation|1. Installation]]
* [[2. Usage|2. Usage]]
* [[3. Included PHP Extensions|3. Included PHP Extensions]]

## Thanks to
These have helped me create this whole setup, go check them out!

 - [xfrocks/docker-xenforo](https://github.com/xfrocks/docker-xenforo) - the basis for the build script(s)
 - [cristianorsolin](https://github.com/cristianorsolin/docker-php-5.3-apache) - the only `php53-apache` Docker image that worked for me
 - [Sean Handley](https://medium.com/@sean.handley/how-to-set-up-docker-for-mac-with-native-nfs-145151458adc) - cracking the Docker on Mac performance problem
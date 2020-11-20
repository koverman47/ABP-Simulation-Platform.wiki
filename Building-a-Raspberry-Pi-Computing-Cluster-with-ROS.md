# Introduction

<img src="https://github.com/koverman47/ABP-Simulation-Platform/blob/main/images/rpi_cluster.jpg?raw=true" width="192" height="256">


# Parts Needed
* [Cluster Casing x 1](https://www.amazon.com/gp/product/B0844YSJWB/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* [64 GB SD Card x 1](https://www.amazon.com/gp/product/B08FX3BDBX/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)
* [16 GB SD Card x 7](https://www.amazon.com/gp/product/B073K14CVB/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [Ethernet Switch x 1](https://www.amazon.com/gp/product/B00A121WN6/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [USB-C Cables x 8](https://www.amazon.com/gp/product/B087NDY4ND/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [Raspberry Pi 4B x 8](https://www.amazon.com/gp/product/B07TC2BK1X/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [Ethernet Cable x 8](https://www.amazon.com/gp/product/B003EE30JM/ref=ppx_yo_dt_b_asin_title_o05_s01?ie=UTF8&psc=1)
* [Multi-Port USB PSU x 2](https://www.amazon.com/gp/product/B0773K737F/ref=ppx_od_dt_b_asin_title_s00?ie=UTF8&psc=1)
* [64 GB USB Drive x 1](https://www.amazon.com/Samsung-BAR-Plus-64GB-Champagne/dp/B07BPHN7LV/ref=sr_1_4?crid=TVXEZ1H0XAFN&dchild=1&keywords=64gb+usb+drive&qid=1605907710&sprefix=64+gb+usb%2Caps%2C227&sr=8-4)

Approximate Cost: $800

# Additional Software:
* [Balena Etcher](https://www.balena.io/etcher/)
* [Raspi OS Lite](https://www.raspberrypi.org/software/operating-systems/)

# Setting Up the Cluster
Thanks to [Garret Mills](https://medium.com/@glmdev) setting up a computing cluster can be very easy once you have all the hardware and software parts. Follow this tutorial here: [Building a Raspberry Pi Cluster](https://medium.com/@glmdev/building-a-raspberry-pi-cluster-784f0df9afbd). You can skip step 0, and end after step 5.1, unless [SLURM](https://slurm.schedmd.com/documentation.html) is wanted for your cluster in which case you can complete the entire tutorial.

# Installing ROS Melodic on a Raspberry Pi
* Instructions for installing on RPi Debian Buster [here](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Melodic%20on%20the%20Raspberry%20Pi)
* Instructions for installing on RPi Stretch Lite [here](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-running-raspbian-stretch-lite/)

# Configuring ROS for Multiple Machines
* Network Setup [here](http://wiki.ros.org/ROS/NetworkSetup)
* MultipleMachines Tutorial [here](http://wiki.ros.org/ROS/Tutorials/MultipleMachines)

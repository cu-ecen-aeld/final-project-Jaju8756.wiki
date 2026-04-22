# Overview
This page provides an overview of Jacqulin Justin's contribution to the AESD Final Project .
# Video Outline
See <TODO: insert link to video>

The video demonstrates:

    Setup of widget X
    Connect to widget X using widget Y
    Show feature Z of Widget X

## Challenges
My most difficult challenge when implementing this project were:

* Buildroot configuration and system integration: Adding post-image scripts, and ensuring configurations propagated correctly into the final image was challenging. Debugging why `config.txt` changes were not reflected required understanding the full build pipeline.

## Lessons Learned


The most important topics I learned from this project were:

* End-to-end embedded Linux system design: I learned how to build a complete embedded system from scratch: configuring Buildroot, integrating hardware interfaces, developing applications, and deploying a working system on real hardware.

* Low-level hardware communication (SPI, I2C, GPIO): This project strengthened my understanding of how Linux exposes these interfaces through device files like `/dev/spidev*`, `/dev/i2c-*`, and GPIO chips.

* Debugging methodology in embedded systems: I developed a structured debugging approach by isolating components (ADC test, GPIO test, OLED test), validating each layer independently, and then integrating them.

* User-space vs kernel-space responsibilities: I learned how to separate hardware control in user space while understanding how kernel drivers provide structured interfaces.

* Build systems and cross-compilation: I gained experience with cross-compilation, toolchains, and Buildroot’s package system, which is essential for embedded Linux development.

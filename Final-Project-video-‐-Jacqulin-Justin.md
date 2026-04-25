# Overview
This page provides an overview of Jacqulin Justin's contribution to the AESD Final Project .
# Video Outline
See [TicTacToe Demo- AESD]([https://drive.google.com/file/d/14zdti8m_DQDCHHiKr9nCnVf8g3LC1sWY/view?usp=drivesdk](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdrive.google.com%2Ffile%2Fd%2F14zdti8m_DQDCHHiKr9nCnVf8g3LC1sWY%2Fview%3Fusp%3Ddrivesdk&data=05%7C02%7CJaju.Justin%40colorado.edu%7C3f27e4ff4a6b4230186b08dea321a477%7C3ded8b1b070d462982e4c0b019f46057%7C1%7C0%7C639127562037440460%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=XxppVCJO3xRDtnChXJjd10H9J8AcmEOkLi6QzWbhB40%3D&reserved=0))

The presentation demonstrates:
* Hardware Setup
* Software Architecture
* Game Features
* Synchronization Approach
* Improvements (Future Work)


## Challenges
My most difficult challenge when implementing this project were:
* Hardware platform selection and transition: The project was initially planned on BeagleBone Black for its built-in ADC, but due to configuration and integration challenges, I migrated to Raspberry Pi 4. This required redesigning the input system using an external MCP3002 ADC and adapting the entire software stack accordingly. 

* Buildroot configuration and system integration: Adding post-image scripts, and ensuring configurations propagated correctly into the final image was challenging. Debugging why `config.txt` changes were not reflected required understanding the full build pipeline.


## Lessons Learned


The most important topics I learned from this project were:

* End-to-end embedded Linux system design: I learned how to build a complete embedded system from scratch: configuring Buildroot, integrating hardware interfaces, developing applications, and deploying a working system on real hardware.

* Low-level hardware communication (SPI, I2C, GPIO): This project strengthened my understanding of how Linux exposes these interfaces through device files like `/dev/spidev*`, `/dev/i2c-*`, and GPIO chips.

* Debugging methodology in embedded systems: I developed a structured debugging approach by isolating components (ADC test, GPIO test, OLED test), validating each layer independently, and then integrating them.

* User-space vs kernel-space responsibilities: I learned how to separate hardware control in user space while understanding how kernel drivers provide structured interfaces.

* Build systems and cross-compilation: I gained experience with cross-compilation, toolchains, and Buildroot’s package system, which is essential for embedded Linux development.

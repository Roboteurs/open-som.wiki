# Welcome to openSOM

OpenSOM is a System on Module standard to allow for design flexibility when integrating embedded systems into an application. OpenSOMs main purpose is to create a system that allows embedded processors and their support peripherals to be interchanged between designs by utilizing a standard footprint and power power specification. 

## Possible Design Considerations
* A standard footprint (possibly pin headers, mezzanine connectors, or card edge)
* Defined power system (ie. 5v into the board, regulation and power must be on board)
* GPIO logic level
* A standard set of peripherals that will appear of the footprint (SPI, HDMI, DSI, GPIO, CAN, etc...)
* A mechanical size standard

Eventually this repo will contain a kiCAD template of the design as well as an example SOM design.  

## Existing Designs
There are a lot of existing designs already. I will put some of the noteworthy ones below.
* [Olimex A20](https://www.olimex.com/Products/SOM/A20/A20-SOM/)  
* [Raspberry Pi Compute Module](https://www.raspberrypi.org/blog/raspberry-pi-compute-module-new-product/)
* [PhyCore](http://phytec.com/products/system-on-modules/phycore/am335x/)
* [iMx6 SolidRun](https://www.solid-run.com/freescale-imx6-family/imx6-som/)

## Motivation
On several occasions I have been required to re-integrate a different processor into an existing deigns. This has often led to a lot of footwork re-routing PCBs, testing and debugging. This has motivated me to make a standard SOM footprint for my projects. 

The reason SOMs are created is generally to simplify board design. If you want to integrate an iMx6 processor into your data acquisition design you are going to need to have quite the stack up for your PCB and you will be doing a lot of routing. An SOM removes all this work and cost of having a 4+ layer board. All you have to do is layout the footprint of the SOM, and often the manufacturing will do this for you. 

The benefits of having a standard openSOM module is that it allows people to easily share and integrate complex designs. While sharing the cost with the community. My hope for this project is that it allows people to add more powerful processing and networking features to their design. It also reduces the inherent development risks that come with high-speed routing and large pin count integrations.     

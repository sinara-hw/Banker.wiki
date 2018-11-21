Banker is versatile 128 LVTTL GPIO module. It has flexible connectivity and ICE40HX8K-CT256 FPGA.
Interfaces include:
- 8 x 8 channel IDC connectors, compatible with IDC-BNC and future IDC-SMA.
- 2 x 32 channel VHDCI connectors.
- 2 downstream EEM connectors that enable daisy-chain conenction of several Banker modules.
- front panel DC Jack and rear side Molex supply connector.

All outputs can be configured  either as 3.3 or 5V. They can drive 50R load when set to 5V.
FPGA can is configured from on-board FLASH. FLASH can be updated over I2C or with on-board SPI connector.

![Banker](https://github.com/sinara-hw/Banker/blob/master/Banker_Top.PNG)

For VHDCI connectors there are several DIN-rail compatible modules foreseen. They are interconnected using edge connectors and can be configured as mix of 4 modules of following type:
- 8 channel D-SUB
- 8 channel BNC
- 8 channel SMA

VHDCI cable is connected to either non-buffered or buffered DIN adapter that distributes signals to neighbouring DIN modules.

![DIN_subsystem](https://user-images.githubusercontent.com/4325054/45636959-919c9e80-baa9-11e8-90de-5db83b6e3874.png)


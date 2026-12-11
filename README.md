# KivoPad

KivoPad is a custom macropad running on ZMK firmware featuring 14 mechanical switches with hot-swap sockets and  2 encoders. The switches can be programmed to any action and thanks to ZMK the whole macropad is wireless.

The keyboard uses a cheap NRF ProMicro board with the NRF52840 ic. This board is pin compatible with the NiceNano v2 and is running with the same ic.

This project was made as a part of my week 5 submission to Half Life.

|             Front Picture               |             Back Picture              |
|-----------------------------------------|---------------------------------------|
|![front](/Pic/PCB_KivoPad_v1.0_front.png)|![back](/Pic/PCB_KivoPad_v1.0_back.png)|

## PCB Design

The PCB is a 2 Layer board. The front houses the switches, the encoders and the NFR ProMicro microcontroller. The back side has the diodes and the hot-swap sockets.

All of the PCB files can be found in the [PCB_Files](/PCB_FIles/) folder. There you can also find the BOM for the PCB.

![PCB](/Pic/PCB_KivoPad_v1.0.png)

For anyone interested here is the schematic:

![Schematic](/Pic/SCH_Schematic1.svg)

## 3D Case

![3D case](/Pic/3D_Case_KIvoPad_v1.0.png)

You can find all of the KivoPad Case files in the [3D_Files](/3D_Files/) folder. Any Cherry MX compatible keycaps will work, even 3D printed ones.

## Firmware Installation

Note: The keybindings defined in the firmware are just there for testing purposes, you can use the ZMK Studio website to create your desired keybindings. See [Changing The Keybindings](#changing-the-keybindings) for more info.

1. Download the latest firmware file created by Github Actions. (See [Firmware](/Firmware/))
2. Unzip the file. (You should get a .uf2 file)
3. Connect the KivoPad with a USB cable to your PC.
4. Press the RESET button on the PCB.
5. A new drive named "Nice Nano" should pop up. Drag the firmware file that you unzipped into the drive.
6. That's it the drive should auto eject once the transfer is completed. Connect to your KivoPad via Bluetooth and enjoy.

## Changing The Keybindings

Once the firmware is flashed you get a default set of keybindings. To change them navigete to [ZMK Studio](https://zmk.studio/) and connect your KivoPad. You will be prompted for you to unlock your keyboard. The keyboard unlock button is the second encoder button.

## BOM

Please note that some of the parts on LCSC have a minimum ordering quantity.

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
|---|---|---:|---:|---:|---|
| PCB | 1 | JLCPCB | $10.80 | $10.80 | [JLCPCB](https://jlcpcb.com/) |
| 100nF Capacitor CL05B104KB54PNC (C307331) - MOQ 100 (need 4) | 100 | LCSC | $0.0087 | $0.87 | [LCSC](https://www.lcsc.com/product-detail/C307331.html) |
| 1N4148WS Diode (C917117) - MOQ 50 (need 16) | 50 | LCSC | $0.0083 | $0.42 | [LCSC](https://www.lcsc.com/product-detail/C917117.html) |
| 5.1kΩ Resistor 0402WGF5101TCE (C25905) - MOQ 100 (need 4) | 100 | LCSC | $0.0008 | $0.08 | [LCSC](https://www.lcsc.com/product-detail/C25905.html) |
| Tactile Switch KMR221GLFS (C72443) | 1 | LCSC | $1.2041 | $1.20 | [LCSC](https://www.lcsc.com/product-detail/C72443.html) |
| Slide Switch JS202011SCQN (C221666) | 1 | LCSC | $1.2455 | $1.25 | [LCSC](https://www.lcsc.com/product-detail/C221666.html) |
| Rotary Encoder EC11E15244B2 (C470754) | 2 | LCSC | $2.4063 | $4.81 | [LCSC](https://www.lcsc.com/product-detail/C470754.html) |
| Keyboard Switch CPG151101D13 (C49234235) - need 14 (sold in 5s) | 15 | LCSC | $0.1086 | $1.63 | [LCSC](https://www.lcsc.com/product-detail/C49234235.html) |
| Keyboard Switch CPG151101S11-2 (C49352235) - need 14 (sold in 10s) | 20 | LCSC | $0.0463 | $0.93 | [LCSC](https://www.lcsc.com/product-detail/C49352235.html) |
| 500mAh Battery | 1 | Amazon | $8.99 | $8.99 | [Amazon](https://www.amazon.com/dp/B0CNLN7F24?_encoding=UTF8&th=1) |
| NRF ProMicro | 1 | Amazon | $7.99 | $7.99 | [Amazon](https://www.amazon.com/NRF52840-Development-Bluetooth-Wireless-Electronics/dp/B0GSZ7FD6T?crid=28RUQAMFK7QT&dib=eyJ2IjoiMSJ9.GWqFJJiGzPOkrPepnTW2lg0pKNpktU-gSLKc1_Ol_DiJiCMFsY3ptQin8xmzcyVmzBP6vw3q7lq2BLuM6pd1Re0Sm8vf3-ntIHdseWcDm_J9-y97sNE2W_M1EGpSsGQA0I3fdi4X4wzkXUPc2N7chNvlcFz30ovYs32drentfmamaVW2p8rHEmWKn-y1dN6axAHIjgqZnuNgHV6PRnLASYTqnfzWHgj3WK2OousnZhc.e4BAtEWwEBqlHYGfbpeY_3F9Lf-DXQJkWgH1FxNQJuk&dib_tag=se&keywords=nrf%2Bpro%2Bmicro&qid=1794163024&sprefix=nrf%2Bpr%2Caps%2C346&sr=8-4&th=1) |
| Estimated total shipping | 1 |  |  | $10.00 |  |
| **Estimated TOTAL** |  |  |  | **$48.97** |  |

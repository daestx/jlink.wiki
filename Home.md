# Welcome to the J-Link wiki!

![](https://user-images.githubusercontent.com/93374366/219872598-b1e039b1-895d-4bb5-a03c-f7b0ed1b47d7.png)

This adapter allows various use cases to be implemented to program an STM32 microcontroller via ARMs Serial Wire Debug (SWD).



## 1. Using a Segger J-Link to program a STM32 device

The following picture shows the 20 pin pinout of the J-Link connector

![image](https://user-images.githubusercontent.com/93374366/219881589-dea534f7-17ce-4a16-926f-bed6f6039ddb.png)


Usually, pin SWO (Serial Wire Output) trace port is not required for SWD communication. Often it is even not population on the micro as in STM32L021xx Devices. Two different reset lines are led out on the adapter. Pin 3 (nTRST) and PIN 15 (nRESET) can optionally be connected to the nRST of the target microcontroller via solder bridges. Normally SB2 (nRESET) is soldered.

Further information can be found on Seggers' website.
https://www.segger.com/products/debug-probes/j-link/technology/interface-description/

To connect the adapter to the target hardware, I decided to use a TagConnect cable for my applications. Although these cables are not cheap, they offer two distinct advantages. First, you don't have to solder a connector on the target hardware. This saves a few cents with each PCB. Secondly, the required footprint on the PCB is quite small, especially for the connector variant without legs. More information about the TagConnect cables can be found here:

https://www.tag-connect.com/product/tc2030-idc-nl

https://www.tag-connect.com/product/tc2030-idc-6-pin-tag-connect-plug-of-nails-spring-pin-cable-with-legs


The following circuit diagram shows how the connection must be wired on the target hardware.

You can also find an Altium PCB library in the file repository. The library contains the 6pin connector in the NL variant as well as in the "legged" variant.


![image](https://user-images.githubusercontent.com/93374366/219879287-8025b10a-6fe2-400e-abd1-5ebbe936be08.png)

## 2. Using a Segger J-Link to program a ST Nucleo board
A 6 pin female connector can be soldered into P3 of the adapter. This is then to be connected to the SWD connector of a Nucleo board. The pinout of the SWD connector is described in the table above. Furthermore, it must be checked whether pin 1 (VDD_Target) is assigned on the Nucleo Board. This is not the case with my board (Nucleo-F030R8). In this case you can use P1 on the adapter and connect a cable from there to a 3V3 connector, for example on the POWER connector. If the controller is to be programmed on the Nucleo board, the two jumpers in the connector marked orange must be set.

![image](https://user-images.githubusercontent.com/93374366/219882399-55a23a80-b471-46d3-a0c0-a6f59e2fe2af.png)

## 3. Using a ST Nucleo board as a ST-Link debugger
If the jumpers on the orange marked connector are open, the Nucleo board can be used as a debugger. To do this, plug the adapter connectro at P3 into the Nucleo board and connect the TagConnect cable to the target hardware.




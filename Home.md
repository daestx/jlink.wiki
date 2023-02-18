# Welcome to the J-Link wiki!

![](https://user-images.githubusercontent.com/93374366/219872598-b1e039b1-895d-4bb5-a03c-f7b0ed1b47d7.png)

This adapter allows various use cases to be implemented to program an STM32 microcontroller via ARMs Serial Wire Debug (SWD).

![image](https://user-images.githubusercontent.com/93374366/219879287-8025b10a-6fe2-400e-abd1-5ebbe936be08.png)

## 1. Using a Segger J-Link to program a STM32 device

The following picture shows the 20 pin pinout of the J-Link connector

<img src="https://user-images.githubusercontent.com/93374366/219879719-0a58939c-8d52-4ea8-8533-335439b09e25.png" width=50% height=50%>




Segger |   |   | Nucleo |  
-- | -- | -- | -- | --
1 | VTref | White | 1 | VDD_Target
4 | GND | Yellow | 3 | GND
7 | TMS | Grey | 4 | SWDIO
9 | TCK | Green | 2 | SWCKL
13 | TDO | Blue | 6 | SWO
15 | Reset | Orange | 5 | NRST



## Using a Segger J-Link to program a ST Nucleo board



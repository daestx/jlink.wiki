# Welcome to the J-Link wiki!

![](https://user-images.githubusercontent.com/93374366/219872598-b1e039b1-895d-4bb5-a03c-f7b0ed1b47d7.png)

This adapter allows various use cases to be implemented to program an STM32 microcontroller via ARMs Serial Wire Debug (SWD).

![image](https://user-images.githubusercontent.com/93374366/219879287-8025b10a-6fe2-400e-abd1-5ebbe936be08.png)

## 1. Using a Segger J-Link to program a STM32 device

The following picture shows the 20 pin pinout of the J-Link connector

<table>
<tr>
<th>
<img src="https://user-images.githubusercontent.com/93374366/219879719-0a58939c-8d52-4ea8-8533-335439b09e25.png" height="60%"  width="60%">
</th>
<th>
<table style="width: 339px;">
<tbody>
<tr>
<td style="width: 56px;">&nbsp;Segger</td>
<td style="width: 95.375px;">Segger Pins&nbsp;</td>
<td style="width: 43.625px;">Nucleo&nbsp;</td>
<td style="width: 140px;">Nucleo Pins&nbsp;</td>
</tr>
<tr>
<td style="width: 56px;">&nbsp;1</td>
<td style="width: 95.375px;">&nbsp;VTref</td>
<td style="width: 43.625px;">&nbsp;1</td>
<td style="width: 140px;">VDD_Target</td>
</tr>
<tr>
<td style="width: 56px;">&nbsp;4</td>
<td style="width: 95.375px;">&nbsp;GND</td>
<td style="width: 43.625px;">&nbsp;3</td>
<td style="width: 140px;">GND</td>
</tr>
<tr>
<td style="width: 56px;">&nbsp;7</td>
<td style="width: 95.375px;">&nbsp;TMS&nbsp;&nbsp;</td>
<td style="width: 43.625px;">&nbsp;4</td>
<td style="width: 140px;">SWDIO</td>
</tr>
<tr>
<td style="width: 56px;">&nbsp;9</td>
<td style="width: 95.375px;">&nbsp;TCK</td>
<td style="width: 43.625px;">&nbsp;2&nbsp;</td>
<td style="width: 140px;">&nbsp;SWCKL</td>
</tr>
<tr>
<td style="width: 56px;">13</td>
<td style="width: 95.375px;">&nbsp;TDO</td>
<td style="width: 43.625px;">&nbsp;6&nbsp;</td>
<td style="width: 140px;">&nbsp;SWO</td>
</tr>
<tr>
<td style="width: 56px;">15</td>
<td style="width: 95.375px;">&nbsp;Reset</td>
<td style="width: 43.625px;">&nbsp;5&nbsp;</td>
<td style="width: 140px;">&nbsp;NRST</td>
</tr>
</tbody>
</table>
</th>
</tr>

Usually, pin SWO (Serial Wire Output) trace port is not required for SWD communication. Often it is even not population on the micro as in STM32L021xx Devices.


## 2. Using a Segger J-Link to program a ST Nucleo board



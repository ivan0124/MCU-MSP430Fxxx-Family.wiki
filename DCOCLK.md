* `DCOCLK` is generated from [[FLLREFCLK]], `DCOCLK = D*(N+1)*FLLREFCLK/n`
* using register `UCSCTL1` to set `DCOCLK` frequency range ([[DCOCLK frequency range Example]])
* using register `UCSCTL2` to set `D` and `N` parameters
* using register `UCSCTL3` to set [[FLLREFCLK]] and `n`

for register `UCSCTL1`, `UCSCTL2`, `UCSCTL3` detail, please check:
[MSP430F5xx_UserGuide.pdf](http://139.162.35.49/image/MSP430Fxxx/MSP430F5xx_UserGuide.pdf) `5.4 UCS Registers`

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_4.png) 
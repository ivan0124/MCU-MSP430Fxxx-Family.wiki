* `DCOCLK` is generated from [[FLLREFCLK]], `DCOCLK = D*(N+1)*FLLREFCLK/n`
* using register `UCSCTL1` to set `DCOCLK` frequency range ([[DCOCLK frequency range Example]])
* using register `UCSCTL2` to set `D` and `N` parameters
* using register `UCSCTL3` to set [[FLLREFCLK]] and `n`

for register `UCSCTL1`, `UCSCTL2`, `UCSCTL3` detail, please check:
[MSP430_SystemClock.pdf](http://139.162.35.49/image/MSP430Fxxx/MSP430_SystemClock.pdf)  `1.4.2 UCSCTL1 Register` in page 18~20

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_4.png) 
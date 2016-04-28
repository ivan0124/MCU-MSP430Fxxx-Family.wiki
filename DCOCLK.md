* `DCOCLK` is generated from [[FLLREFCLK]], `DCOCLK = D*(N+1)*FLLREFCLK/n`
* using register `UCSCTL1` to set `DCOCLK` frequency range ([[DCOCLK frequency range Example]])
* using register `UCSCTL2` to set `D` and `N` parameters
* using register `UCSCTL3` to set [[FLLREFCLK]] and `n`

for register `UCSCTL1`, `UCSCTL2`, `UCSCTL3` detail, please check:
[MSP430_SystemClock.pdf](http://139.162.35.49/image/MSP430Fxxx/MSP430_SystemClock.pdf)

for `DCOCLK` frequency range, please check:
[MSP430f5419a.pdf](http://139.162.35.49/image/MSP430Fxxx/MSP430f5419a.pdf) `5.20 DCO Frequency` in page 26
![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_4.png)
![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_2.png)

* `ACKL`,`SMCLK`, `MCLK` can generated from `Source clock` by setting register `UCSCTL4`
* `Source clock` could be set as one of `XT1CLK`, `VLOCLK`, `REFOCLK`, [[DCOCLK]] or `XT2CLK`

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_4.png)
* `DCOCLK = D*(N+1)*FLLREFCLK/n`
* using register `UCSCTL1` to set `DCOCLK` frequency range
* using register `UCSCTL2` to set `D` and `N` parameters
* using register `UCSCTL3` to set [[FLLREFCLK]] and `n`
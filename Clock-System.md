![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_2.png)

* `ACKL`,`SMCLK`, `MCLK` can specify `Source clock` by setting register `UCSCTL4`

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_3.png)
* `FLLREFCLK` can specify `Source clock` by setting register `UCSCTL3`

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_4.png)
* `DCOCLK = D*(N+1)*FLLREFCLK/n`
* using register `UCSCTL1` to set `DCOCLK` frequency range
* using register `UCSCTL2` to set `D` and `N` parameters
* using register `UCSCTL3` to set [[FLLREFCLK]] and `n`
![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_2.png)

* `ACLK`,`SMCLK`, `MCLK` can generated from one of the `Source clock` by setting register `UCSCTL4`
* `Source clock` could be set as `XT1CLK`, `VLOCLK`, `REFOCLK`, [[DCOCLK]] or `XT2CLK`

for register `UCSCTL4` detail, please check:
[MSP430_SystemClock.pdf](http://139.162.35.49/image/MSP430Fxxx/MSP430_SystemClock.pdf) `1.4.5 UCSCTL4 Register` in page 21

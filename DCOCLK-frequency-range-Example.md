*Assume `DCOCLK` is `8MHz`. we should set `DCORSELx=5` which is bits in `UCSCTL1` register. 

We check the below figure and `DCOCLK` should meet the equation:

`DCO frequency(5,0)max < DCOCLK < DCO frequency(5,31)min`. ===> 6MHz < 8MHz <  23.7MHz

![image link](http://139.162.35.49/image/MSP430Fxxx/SystemClock_20160428_5.png)
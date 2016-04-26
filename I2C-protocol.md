* START
<pre>
SDA:High to Low
SCL:High
</pre>

* STOP
<pre>
<pre>
SDA:Low to High
SCL:High
</pre>
</pre>
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_2.png)

* Data Valid
<pre>
SDA:High(1) or Low(0)
SCL:High
</pre>
* Change Data
<pre>
SDA:High -> Low.  Low -> High
SCL:Low
</pre>
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_4.png)

* ACK ( 9th bit data)
<pre>
SDA:Low
SCL:High
</pre>

* NACK ( 9th bit data)
<pre>
SDA:High
SCL:High
</pre>

* Slave `ADDRESS`(1-7 bits) and `R/W` (8th bit): The first bytes after `START`
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_3.png)

* READ/WRITE direction
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_5.png)

* Sample Packets:
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_6.png)
![image link](http://139.162.35.49/image/MSP430Fxxx/I2C_20160426_7.png)

Refs: [I2C specification pdf](http://139.162.35.49/image/MSP430Fxxx/UM10204.pdf)


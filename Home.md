Welcome to the mt_reflowcnt wiki!

MAX31855 はまだ手に入る。

LCD は多分これ https://akizukidenshi.com/catalog/g/gP-00039/ でも 4bit モードの話を見つけられていない。

ATMEGA のピンアサインは、
- PC0 = リレー = Analog in 0
- PC1 = リレー = Analog in 1
- PD0 = シリアル？ = Digital 0
- PD1 = シリアル？ = Digital 1
- PD2 = LCD = Digital 2
- PD3 = LCD = Digital 3
- PD4 = LCD = Digital 4
- PD5 = LCD = Digital 5
- PD6 = LCD = Digital 6
- PD7 = LCD = Digital 7
- PB0 = スタートボタン = Digital 8
- PB1 = 外部の何か？ = Digital 9
- PB2 = Thermocouple = Digital 10
- PB3 = プログラマ = Digital 11
- PB4 = Thermocouple、プログラマ = Digital 12
- PB5 = Thermocouple、プログラマ = Digital 13

https://wiki.onakasuita.org/pukiwiki/?Arduino%2F%E3%83%94%E3%83%B3%E9%85%8D%E7%BD%AE

電源

https://docs.arduino.cc/learn/electronics/power-pins

液晶の VDD-VO は 4.2～4.8V 程度。5V を供給するなら、VO は 0.2～0.8V で調整。最大 6mA なら 0.2V のとき 33Ω


https://www.switch-science.com/catalog/1690/

https://mag.switch-science.com/2013/10/15/toaster-controller/

http://trac.switch-science.com/wiki/Solder_Toaster_Controller

https://docs.arduino.cc/learn/

https://docs.arduino.cc/learn/electronics/power-pins

https://docs.arduino.cc/learn/microcontrollers/digital-pins

http://www.musashinodenpa.com/arduino/ref/index.php?f=1&pos=931
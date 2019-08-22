# BUM (Build of Materials)

## 1. Raspberry pi:

A raspberry pi with wifi 
Even raspberry pi zero w can be enough, its better minimum "raspberry pi 3 B": hats are bigger, and USB ports can be very useful (microphones, webcams...)

### 1.1 a SD Card. Minimum 8GB, recomended 32 GB. Is very important quallity good A1 speed. I allways use SanDisk Ultra and zero problems in lots of rpis and more than 5 years.

### 1.2 a very good 5V micro-usb power adaptor. Those from oficial RPI foundation are good.


## 2. Sensors:

2.1 EZO pH Circuit | Atlas Scientific

2.2 EZO ORP Circuit | Atlas Scientific

2.3 one or two carrier board Carrier boards | Atlas Scientific (I need a new post to explain this).

2.4 one DS18B20 waterproof digital temperature probe ( € 0.21 16% de DESCUENTO|1 M/2 M/2,5 M/3 M DS18B20 Paquete de acero inoxidable impermeable DS18b20 temperatura de la sonda sensor de 18b20 para Arduino Diy Kit-in Sensores from Componentes y suministros electrónicos on Aliexpress.com | Alibaba Group ) and a 4.7Kohms resistance. Directly connected to the GPIO.

## 3. Relays:

3.1 stackable gpio relays hat with 4 or 6 relays 
With this solution do not have to weld (but only 5A max current). There are hats with 6 and 8 relays, and even can be stackable (2x6, 3x6 ...)

Take into account that pump can`t be controlled directly with this relays (max 5A for resistive loads, but 2 or less for inductive loads like motors).

3.2 2 Contactors with 2 poles NO (Normally Open) and rated 

3.3 A manual switch to manage pump without rpi ( for maintenance issues).
Please see conection of all this  [here](https://github.com/segalion/raspipool/wiki/Conenction-of-relays-for-pump-control)


## 4. Others (non core system):

4.1 Pipes: PVC bypass in returning flow between output filter and input to pump, with 3 probe inputs. and two injection valves (80 cm after the bypass), in main return flow pipes.

4.2 Peristaltic pump for muriatic acid injection (pH control)

4.3 Peristaltic pump for bleach injection (sanitization depending on ORP)

4.5. A standard pH probe (BNC connector)

4.6. A standar ORP probe (BNC connector)

4.7 two 2meter BNC cable extensor (male-female)

4.8 A IP65 box to get all inside (rpi + carrier boards + relays).

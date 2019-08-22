# BUM (Build of Materials)

## 1. Raspberry pi:

A raspberry pi with wifi 
Even raspberry pi zero w can be enough, its better minimum "raspberry pi 3 B": hats are bigger, and USB ports can be very useful (microphones, webcams...)

1) a SD Card. Minimum 8GB, recomended 32 GB. Is very important quallity good A1 speed. I allways use SanDisk Ultra and zero problems in lots of rpis and more than 5 years.

2) a very good 5V micro-usb power adaptor. Those from oficial RPI foundation are good.


## 2. Sensors:

1) EZO pH Circuit | Atlas Scientific

2) EZO ORP Circuit | Atlas Scientific

3) one or two carrier board Carrier boards | Atlas Scientific (I need a new post to explain this).

4) one DS18B20 waterproof digital temperature probe ( € 0.21 16% de DESCUENTO|1 M/2 M/2,5 M/3 M DS18B20 Paquete de acero inoxidable impermeable DS18b20 temperatura de la sonda sensor de 18b20 para Arduino Diy Kit-in Sensores from Componentes y suministros electrónicos on Aliexpress.com | Alibaba Group ) and a 4.7Kohms resistance. Directly connected to the GPIO.

## 3. Relays:

3.1 stackable gpio relays hat with 4 or 6 relays 
With this solution do not have to weld (but only 5A max current). There are hats with 6 and 8 relays, and even can be stackable (2x6, 3x6 ...)

Take into account that pump can`t be controlled directly with this relays (max 5A for resistive loads, but 2 or less for inductive loads like motors).

3.2 Two [Contactors](https://aliexpress.com/item/32845235174.html) with 2 poles, NO (Normally Open),230AC controlled, and rated with 'AC-7b' or 'AC-3' (kind of electrical equipment) more than your pump requirements (amperes or watts). 

3.3 A manual switch to manage pump without rpi ( for maintenance issues).
Please see conection of all this  [here](https://github.com/segalion/raspipool/wiki/Conenction-of-relays-for-pump-control)

## 4. Others (non core system):

1) Pipes: PVC bypass in returning flow between output filter and input to pump, with 3 probe inputs. and two injection valves (80 cm after the bypass), in main return flow pipes.

2) Two [Peristaltic pumps](https://aliexpress.com/item/32972643254.html) for muriatic acid injection (pH control) and bleach injection (sanitization depending on ORP). Remenber one or two 12V power supply

3) A standard [pH probe](https://aliexpress.com/item/32964889041.html) (BNC connector)

4) A standard [ORP probe](https://aliexpress.com/item/32284801108.html) (BNC connector)

5) two BNC cable extensor (2-3 meter male-female)

6) A IP65 box to get all inside (rpi + carrier boards + relays).


NOTE: Links proposed are just to take a quick look and/or minimum price reference. Please dont take it as recomendation.


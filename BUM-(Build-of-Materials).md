# BUM (Build of Materials)

## 1. Raspberry pi:

A raspberry pi with wifi 
Even raspberry pi zero w can be enough, its better minimum "raspberry pi 3 B": hats are bigger, and USB ports can be very useful (microphones, webcams...)

1) a SD Card. Minimum 8GB, recomended 32 GB. Is very important quallity good A1 speed. I allways use SanDisk Ultra and zero problems in lots of rpis and more than 5 years.

2) a **very good** 5V micro-usb power adaptor. Those from oficial RPI foundation are good. Its really important because your quality meassurements can depend on this.


## 2. Sensors:

1) [EZO pH Circuit](https://www.atlas-scientific.com/product_pages/circuits/ezo_ph.html) | Atlas Scientific

2) [EZO ORP Circuit](https://www.atlas-scientific.com/product_pages/circuits/ezo_orp.html) | Atlas Scientific

3) one or two carrier board [Carrier boards](https://www.atlas-scientific.com/product_pages/components/ezo-carrier-board.html) | Atlas Scientific (I need a new post to explain this).

4) one one-wire [DS18B20 waterprof](https://aliexpress.com/item/32968031204.html) digital temperature probe and a 4.7Kohms resistance. Directly connected to the GPIO. A stereo jack conectors (male and female) can be 


## 3. Relays:

1) stackable gpio relays hat with [4 relays](https://aliexpress.com/item/32961638909.html) [or 6](https://aliexpress.com/item/32997012084.html) controlling :
  - pump on/off and pump speed (high/low)
  - muriatic injection (to reduce pH) and bleach injection / SWG control.
With this solution do not have to weld (but only 5A max current). There are hats with 6 and 8 relays, and even can be stackable (2x6, 3x6 ...). 

Take into account that pump can`t be controlled directly with this relays (max 5A for resistive loads, but 2 or less for inductive loads like motors).

2) One or two [Contactors](https://aliexpress.com/item/32845235174.html),with 2 poles, 230AC controlled, and rated with 'AC-7b' or 'AC-3' (kind of electrical equipment) more than your pump requirements (amperes or watts). 
  - For dual speed pump: first contactor with 2 NO (Normally Open), and second contactor wit 1 NO and 1 NC (normally closed), to select speed
  - For one speed pump: only one contactor with 2 NO (Normally Open)

3) Optional: 
  - a power-measurement relay (sonoff POW R2), to monitorice power consumtion of pump and serve as safe-motor.
  - A manual switch to manage pump without rpi (for maintenance issues), or get contactors with manual switch integraded (like proposed).

Please see conection of all this [here](https://github.com/segalion/raspipool/wiki/Conenction-of-relays-for-pump-control)

## 4. Others (non core system):

1) Pipes: PVC bypass in returning flow between output filter and input to pump, with 3 probe inputs. and two injection valves (80 cm after the bypass), in main return flow pipes. See [how to build a bypass pipe in recirculation](https://github.com/segalion/raspipool/wiki/Bypass-for-sensors)

2) Two [Peristaltic pumps](https://aliexpress.com/item/32972643254.html) for muriatic acid injection (pH control) and bleach injection (sanitization depending on ORP). Remenber one (or two if you want simultaneous injection) 12V power supply.

3) A standard [pH probe](https://aliexpress.com/item/32964889041.html) (BNC connector)

4) A standard [ORP probe](https://aliexpress.com/item/32284801108.html) (BNC connector)

5) two BNC cable extensor (2-3 meter male-female)

6) A IP65 box to get all inside (rpi + carrier boards + relays).



Total cost of the project can be about 350$-500$ with low-rated price equipments (take into account, for example, that only ORP probe can cost from chinnese <20$ to more than 300$ for profesionals).


NOTE: Links proposed are just to take a quick look and/or minimum price reference. Please dont take it as recomendation.


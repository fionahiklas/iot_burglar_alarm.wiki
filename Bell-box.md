- [Bell Box](#bell-box)
  * [Hardware](#hardware)
  * [Wiring](#wiring)
  * [Picture](#pictures)
    - [Close up of wiring](#close-up-of-wiring)
    - [Full circuit board](#full-circuit-board) 


# Bell Box

## Hardware

I originally ordered a two pack of the Honeywell 8EP420 alarm bell boxes, though it seems single
units are only available from [Amazon](https://www.amazon.co.uk/Honeywell-8EP420-RESON8-Security-Alarm/dp/B01D8KIEAQ/ref=sr_1_1?dchild=1&keywords=HOneywell+bell+box&qid=1623582897&sr=8-1) now.  Also available from 
[Farnell](https://cpc.farnell.com/honeywell/8ep420/bell-box-reson8-white-with-blue/dp/SR09445).



## Wiring

One of the alarm boxes is already installed and I wires this with some CAT6 cable.  The connections are as follows

| Terminal name |   Colour     | Description                                    |
| ------------- | ------------ | ---------------------------------------------- |
| Battery +     | Orange       | This is the internal NiCad battery             |
| Battery -     | Orange/white |      "                   "                     |
| RTN -         | Brown        | Tamper return, needs to be held as -VE         |
| Hold off +    | Blue         | Supply 12V positive connection                 |
| Hold off -    | Blue/white   | Supply negative connection                     |
| TRIG -        | Green        | Trigger alarm, needs to be pulled low to trip  |
| STROBE -      | Green/white  | Trigger the xenon strobe light, active low     |


## Operation 

It seems that providing 12V supply to the bell box via the `HOLDOFF` lines prevents the alarm from sounding 
unless the `TRIG` signal is pulled low.  If there is no supply but the battery is attached then the alarm will 
sound.  The `STROBE` signal can be pulled low to trigger the light.




## Pictures

### Close up of wiring

![Cat6 cable connection to bell box terminals](images/IMG_1704.jpeg)

### Full circuit board

![Full circuit board view](images/IMG_1705.jpeg)

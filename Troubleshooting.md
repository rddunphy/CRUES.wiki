This page is for describing any problems we encountered and the solutions we found.


**Raspberry Pi randomly reboots**

Raspberry Pi power light should be steady on; if it flashes regularly, power has dropped to 4.6 V, if it flashes intermittently, power has dropped below the minimum operating voltage.

* Check the battery levels
* Check if anyone else is connected to the same Pi
* Check connections to the power supply (breadboard connections may be intermittent)


**GPIO outputs are ignored**
* Check if they are being reset by `GPIO.cleanup()`
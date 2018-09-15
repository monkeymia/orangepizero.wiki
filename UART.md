UART
============================================================================

UART0 (Debug)
----------------------------------------------------------------------------
Exposed at the 3 pin connector J3

PCB Layout :

::
         
   |      O  3    |
   |      O  2    |
   |      _       |
   |     |_| 1    |
   |              |Ethernet
   +-----------------------

With :
* pin3 : CPUX-UTX (via resistor R133)
* pin2 : CPUX-URX (pull-up resistor 10k to VCC-UARTX == VCC-IO == 3V3/0.8A)
* pin1 : GND


* Typically the RX is connect to the other TX and TX to the other RX
* Voltage converter is required if the other side is not UART 3V3




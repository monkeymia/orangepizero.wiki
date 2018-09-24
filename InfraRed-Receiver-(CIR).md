InfraRed Receiver (CIR)
============================================================================

CPU H3 Datasheet
----------------------------------------------------------------------------

* Full physical layer implementation; 
  In short:  The input signal is sampled with a programmable frequency
  and stores the pulse-width in Run-Length Code 
* Support CIR for remote control
* 64x8 bits FIFO data buffer (MSbit indicates polarity, 7bit length)
* Programmable FIFO thresholds (to reduce noise)

Hardware
----------------------------------------------------------------------------

Pin exposed at 13 pin connector (IR-RX PL11)

Kernel
----------------------------------------------------------------------------

Overlay: 

::

  cir
  Activates CIR (Infrared remote) receiver

  CIR pin: PL11



Misc
----------------------------------------------------------------------------

* http://www.lirc.org/

# LWM2M Standalone
The LWM2M Standalone is an effort to make it possible to use CoAP and LWM2M without using uIP. This is useful in the case when using LWM2M over SMS or other non-IP based communication.

## Needed changes
* Removing processes from CoAP and LWM2M - this is done by changing the processes to periodic callback or regular callbacks depending what the process made use of.
* Replacing all e-timers, etc with periodic callbacks and a Network timer.
* Replacing the hard connection to uIP for sending / receiving data, handling IP addresses, etc.
* Creating more clean and separated ip-buf and ip-address modules
* Examples of how to use CoAP and LWM2M both over uIP and serial communication (e.g. for configuring slip radio or similar).

## Requirement for supporting standalone CoAP and LWM2M
* periodic calls into a timer subsystem (the ntimer or network timer) 
* handling input/output of the CoAP / LWM2M payload

## Current status
* Initial effort to remove hard dependency to uip_buf
* All processes, e-timers and other process and protothread oriented code removed or moved out to
  separat parts.
* CoAP Transport API defined and implemented for incoming and outgoing data to/from CoAP
* Example of how to use the standalone CoAP/LWM2M code in examples/oma-lwm2m/standalone which make
  use of a regular IPv4 connection for the IP-parts (illustrating that it is no longer bound to uIP).


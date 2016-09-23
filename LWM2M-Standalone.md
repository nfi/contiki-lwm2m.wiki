# LWM2M Standalone
The LWM2M Standalone is an effort to make it possible to use CoAP and LWM2M without using uIP. This is useful in the case when using LWM2M over SMS or other non-IP based communication.

## Needed changes
* Removing processes from CoAP and LWM2M - this is done by changing the processes to periodic callback or regular callbacks depending what the process made use of.
* Replacing all e-timers, etc with periodic callbacks and a Network timer.
* Replacing the hard connection to uIP for sending / receiving data, handling IP addresses, etc.
* Creating more clean and separated ip-buf and ip-address modules
* Examples of how to use CoAP and LWM2M both over uIP and serial communication (e.g. for configuring slip radio or similar).

## Requirement for supporting standalone CoAP and LWM2M
* periodic calls into a timer subsystem 
* handling input/output of the CoAP / LWM2M payload

## Current status
* Initial effort to remove hard dependency to uip_buf
* CoAP Transport API defined for incoming and outgoing data to/from CoAP



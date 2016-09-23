# LWM2M Standalone
The LWM2M Standalone is an effort to make it possible to use CoAP and LWM2M without using uIP. This is useful in the case when using LWM2M over SMS or other non-IP based communication.

## Needed changes
* Removing processes from CoAP and LWM2M - this is done by changing the processes to periodic callback or regular callbacks depending what the process made use of.
* Replacing all e-timers, etc with periodic callbacks and a Network timer.
* Replacing the hard connection to uIP for sending / receiving data, handling IP addresses, etc.
* ...

## Current status
* 
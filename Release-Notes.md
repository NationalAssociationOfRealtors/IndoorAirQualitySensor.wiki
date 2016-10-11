v0.7

* Slightly increased board dimensions to accommodate for mounting holes
* Rounded board corners
* Rerouted some traces

v0.6

* Added CCS811 gas sensor (custom eagle library; replaced IAQ core)
* Added thermal isolation for all sensors
* Rearranged all components to accommodate for thermal isolation
* Ripped up all traces and rerouted them based on new arrangement
* Temporarily removed ADMP401 mic + opamp (previous design was incorrect; requires envelop follower circuit for sound intensity measurements from analog signals)
* Disconnected SS pin of radio from the ISP header - no longer necessary, since radio is on board.

v0.5

* Removed NPN transistor
* Increased power trace thickness across the board
* Adjusted decoupling caps for all ICs to be closer
* Adjusted placement for several traces and components
* GND plane more consistent on either side of board

v0.4

* Added SMA connector for antenna
* Shifted some components around to accommodate for SMA antenna pad

v0.3

* Added RFM69HW radio 
* Upgraded to more compact SMD microphone ADMP401


v0.2

* Replaced 5V DC-DC step-up (NCP1402) with 5V voltage regulator (MCP1703)

v0.1

* Initial release






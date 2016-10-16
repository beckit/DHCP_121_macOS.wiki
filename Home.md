Welcome to the DHCP_121_macOS wiki!  Contributions and usage reports are quite welcome.

## To Do ##
* [x] Force option 121 requests on Yosemite without regex 
       (would do sed -i otherwise, may explore how safe regex + sed really is for this use case in future)
* [ ] explore one file download (base64 encode or?)
* [ ] finish exploring clickable installer/uninstallers
* [ ] related to clickable installer: make an icon
* [ ] maybe give project a better name - "DHCP Static routes for old macOS" is wordy but about right... but better than what its called today (DHCP_121_macOS?)
* [ ] explore pattern cleanup (functional cleanup or go with an object)
* [ ] automate the testing 


## Testing Status ##
I am working on creating a virtual machine of each macOS version for most of the rest of dev and test

Testing involves:
1) At least 12 option 121 provided static routes by the DHCP server, inclusive of at least one /8 to /15, one /16 to /23, one /24 and routes sized /27 to /32.

2) multiple gateway targets on locally reachable and unreachable destinations

3) plugging in or turning up every interface at the same time with DHCP on each

4) using a usual topology where one NIC is disabled when both are present and "connected"

5) inserting routes before running the primary script or doing interface changes

6) removing interfaces/turning off interfaces

7) observing the route table with awareness of the test conditions - it should be empty when there is no link on any interface, populated after a few seconds of receiving the DHCP response, etc.


### MacOS ###
* [x] El Capitan
* [x] Yosemite
* [ ] Mavericks
* [ ] Mountain Lion
* [ ] Lion

### Platform/Technology ###
* [x] Macbook Pro (en0 wired, en1 wireless)
* [x] Macbook Air (en0 wireless)
* [ ] Thunderbolt Ethernet
* [ ] Firewire
* [ ] Virtual Mac with one NIC
* [ ] Virtual Mac with two NICs
* [ ] Any Mac with more than two ethernet interfaces


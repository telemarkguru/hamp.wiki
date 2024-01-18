# Hardware Meta Programming Python library

A library for describing, generating and manipulating hardware descriptions.

The manipulation part is important as it enables aspect oriented mechanisms,
like adding DFT signals and logic or hooking up CSRs to an interconnect.
In the latter example, the type of interconnect to use can be chosen without affecting the base RTL description; it could be anything from an I2C serial bus to a full fledge AXI interconnect.
To support this the annotation of meta-data to hardware elements is key. A CSR can be identified as any wire or register that has certain meta-data.
Modifying the hardware hierarchy, e.g. adding and connecting ports through the hierarchy, is also a necessary component in this.



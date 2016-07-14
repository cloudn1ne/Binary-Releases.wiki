### Welcome to the t4e wiki!

**[Supported ECU types](Supported ECU types)**

This project aims to support the T4e type of ECU's - that is any Elise/Exige between MY06-MY10.
Earlier models use the T4 ECU which is not supported, and later models use the T6E which is also not supported. However
there is some chance that some of the OBD functions are similar for the T6E.

**[Interface Types](Interface Types)**

As we tried to keep it low cost, and Arduino UNO R3 and either a Sparkfun or Seedstudio CAN Shield + the 9 Pin SUB-D to OBD Cable is all you need. Total cost is about 40-45EUR via Amazon.

**OBD Functions**

Besides the default OBD Modes the T4e supports some custom OBD modes - the most interesting are 0x11 and 0x22

* [OBD Mode 11](OBD Mode 11) - Reset Learn Data
* [OBD Mode 22](OBD Mode 22) - Enhanced Data
* [OBD Mode 2F](OBD Mode 2F) - Self Tests (be careful)

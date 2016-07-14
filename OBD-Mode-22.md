'''Mode 22 - Enhanced Data'''

PID is 16bit, and the first one starts with a offset of 0x200, as of firmware A131E002 the maximum supported PID is 0x339 (0x200 offset).

There are gaps in that PID range that are not implemented.


See [http://my.warp.at/t4e_dumper/ T4e Dumper] for a windows tool that can dump some of the data via ELM327 compatible adapters

This mode is also supported by Subaru's - [https://subdiesel.wordpress.com/generic/protocols/extended-obd-ii/ SubaruCrew]

{| class="wikitable"
!colspan="4"|Request
!colspan="9"|Reply
|-
!|Mode
!|PID_Hi
!|PID_Lo
!|Description
!|0
!|1
!|2
!|3
!|4
!|5
!|6
!|7
!|Parser

|-
|0x22
|0x2
|0x3
|Idle Air Control Learn Value (AC OFF)
|0x62
|0x2
|0x3
|L1
|L2
|L3
|L4
|
| L/10240= g/sec
Auto learned for Idle Control


|-
|0x22
|0x2
|0x4
|Base Idle Speed related - unknown RPM value
|0x62
|0x2
|0x4
|B1
|
|
|
|
|B = 8 Bit value - 0x0 - 0xFF limited
RPM = 250000 / (480000 / B + 16) * 60

|-
|0x22
|0x2
|0x5
|Final Fuel Injector PWM len ???
|0x62
|0x2
|0x5
|I1
|I2
|I3
|I4
|
|I1-I4 = 32 bit value - PWM Time

Unclear scaling, needs testing

|-
|0x22
|0x2
|0x9
|VVL Hi/Low Cam
|0x62
|0x2
|0x9
|C
|
|
|
|
|C = 1 = High Cam, 0 = Low Cam
|-
|0x22
|0x2
|0xA
|MAF / Catalyst unknown
|0x62
|0x2
|0xA
|M1
|M2
|
|
|
|M1-M2 = 16bit val 

Unknown value calculated from a lookup table that takes MAF as input.

Used  within OBD Catalyst functions. 


|-
|0x22
|0x2
|0xB
|MAF / Catalyst unknown
|0x62
|0x2
|0xB
|M1
|M2
|
|
|
|M1-M2 = 16bit val 

Unknown value calculated from a lookup table that takes MAF as input.

Used  within OBD Catalyst functions.

|-
|0x22
|0x2
|0xC
|Gear Number
|0x62
|0x2
|0xC
|G
|
|
|
|
|G = calculated gear (rpm/speed) 0-6
|-
|0x22
|0x2
|0xD
|Calculated Target Idle Speed
|0x62
|0x2
|0xD
|S
|
|
|
|
|S = Speed that ECU tries to hold for Idle
RPM = (S*5)+600

|-
|0x22
|0x2
|0x11
|Read ECU Type
|0x62
|0x2
|0x11
|A1
|A2
|A3
|A4
|
|A1-A4 = "T4E","T6" ASCII Bytes

|-
|0x22
|0x2
|0x13
|Fuel Air Commanded Ratio (Target AFR)
|0x62
|0x2
|0x13
|A1
|A2
|
|
|
|A1-A2 / 10 = AFR (14.6 ...)
Same as Mode 1 Pid 0x44 but 10 times the precision

|-
|0x22
|0x2
|0x14
|Solenoid Driver Output Status
|0x62
|0x2
|0x14
|SD
|
|
|
|
|SD = Bitmask for L9822 Solenoid Driver

0x1 = fuel pump relay

0x2 = recirculation pump

0x4 = fan fast relay 2

0x8 = fan slow relay 3

0x10 = ac compressor relay

0x20 = TC led

0x40 = VSV Airbox

0x80 = starter relay

|-
|0x22
|0x02
|0x15
|TPMS unknown
|0x62
|0x2
|0x15
|TPMS1
|TPMS2
|TPMS3
|TPMS4
|
|TMPS1-TMPS4 = 8 Bit values 
|
|-
|0x22
|0x02
|0x16
|TPMS unknown
|0x62
|0x2
|0x16
|TPMS
|TPMS
|
|
|
|TMPS-TMPS = 16 Bit value
Affects TMPS LED in Cluster

|-

|-
|0x22
|0x2
|0x18
|Knock Cylinder 4
|0x68
|0x2
|0x18
|K1
|K2
|
|
|
|K1-K2=  16 Bit Knock related val

|-
|0x22
|0x2
|0x19
|Knock Cylinder 1
|0x68
|0x2
|0x19
|K1
|K2
|
|
|
|K1-K2=  16 Bit Knock related val

|-
|0x22
|0x2
|0x1A
|Knock Cylinder 2
|0x68
|0x2
|0x1A
|K1
|K2
|
|
|
|K1-K2=  16 Bit Knock related val

|-
|0x22
|0x2
|0x1B
|Knock Cylinder 3
|0x68
|0x2
|0x1B
|K1
|K2
|
|
|
|K1-K2=  16 Bit Knock related val

|-
|0x22
|0x2
|0x1C
|Read ECU Info 1/8
|0x62
|0x2
|0x1C
|A1
|A2
|A3
|A4
|
|A1-A4=  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x1D
|Read ECU Info 2/8
|0x62
|0x2
|0x1D
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x1E
|Read ECU Info 3/8
|0x62
|0x2
|0x1E
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x1F
|Read ECU Info 4/8
|0x62
|0x2
|0x1F
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x21
|Read ECU Info 5/8
|0x62
|0x2
|0x21
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x22
|Read ECU Info 6/8
|0x62
|0x2
|0x22
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x23
|Read ECU Info 7/8
|0x62
|0x2
|0x23
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x24
|Read ECU Info 8/8
|0x62
|0x2
|0x24
|A1
|A2
|A3
|A4
|
|A1-A4 =  ASCII Bytes - example ("Lotus Elise S - RoW MY10")

|-
|0x22
|0x2
|0x25
|Alternate IAT (2ZZ)
|0x62
|0x2
|0x25
|T1
|
|
|
|
|T1 = Output of lookup table for IAT sensor 
T1 * 0.625 - 40 = Deg C
(LPF'ed)

|-
|0x22
|0x2
|0x26
|Engine Load Number
|0x62
|0x2
|0x26
|L1
|
|
|
|
|L1 =  Engine Load Number

(as used in lookup tables)

|-
|0x22
|0x2
|0x27
|Engine Coolant Temp (ECT)
|0x62
|0x2
|0x27
|T1
|
|
|
|
|T1 = Output of Engine Temp Lookup table
T1 * 0.625 - 40 = Deg C
(unfiltered - no LPF!)

|-
|0x22
|0x2
|0x2D
|ECU Runtime
|0x62
|0x2
|0x2D
|T1
|T2
|
|
|
|T1-T2 = 16 bit val (in 100ms steps)
Time(s)=T/10;
(used for various delays)

|-
|0x22
|0x2
|0x31
|TimingAdvance / Knock related ?
|0x62
|0x2
|0x31
|T4
|T1
|T2
|T3
|
|TX (X=Cylinder) unknown Ignition Timing related value 

|-
|0x22
|0x2
|0x32
|Idle Error Value - unknown
|0x62
|0x2
|0x32
|I1
|I2
|
|
|
|I1-I2 =  16 Bit Idle Error (RPM ?) Value

Only valid if Speed < 5kph or Speed > 5kph and RPM are to high.

|-
|0x22
|0x2
|0x3C
|Idle Air Control Learn Value (AC ON)
|0x62
|0x2
|0x3C
|L1
|L2
|L3
|L4
|
| L/10240= g/sec
Auto learned for Idle Control with AC ON

|-
|0x22
|0x2
|0x3D
|[[WSS]] Left Rear
|0x62
|0x2
|0x3D
|S1
|S2
|
|
|
|S1-S2 =  16 Bit Wheel Speed Value (kmh*100)
|-
|0x22
|0x2
|0x3E
|[[WSS]] Right Rear
|0x62
|0x2
|0x3E
|S1
|S2
|
|
|
|S1-S2 =  16 Bit Wheel Speed Value (kmh*100)

|-
|0x22
|0x2
|0x3F
|[[WSS]] Left Front
|0x62
|0x2
|0x3F
|S1
|S2
|
|
|
|S1-S2 =  16 Bit Wheel Speed Value (kmh*100)
|-
|0x22
|0x2
|0x41
|[[WSS]] Right Front
|0x62
|0x2
|0x41
|S1
|S2
|
|
|
|S1-S2 =  16 Bit Wheel Speed Value (kmh*100)

|-
|0x22
|0x2
|0x42
|TractionControl Slip value
|0x62
|0x2
|0x42
|SV
|
|
|
|
|SV =  8 Bit Slip value of Traction Control
based on actual WSS measurements
|-
|0x22
|0x3
|0x1
|Time at TPS 0-1.5%
|0x62
|0x3
|0x1
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x2
|Time at TPS 1.5-15%
|0x62
|0x3
|0x2
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x3
|Time at TPS 15-25%
|0x62
|0x3
|0x3
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x4
|Time at TPS 25-35%
|0x62
|0x3
|0x4
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x5
|Time at TPS 35-50%
|0x62
|0x3
|0x5
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x6
|Time at TPS 50-65%
|0x62
|0x3
|0x6
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x7
|Time at TPS 65-80%
|0x62
|0x3
|0x7
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x8
|Time at TPS 80-100%
|0x62
|0x3
|0x8
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x9
|Time at RPM 500-1500 rpm
|0x62
|0x3
|0x9
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xA
|Time at RPM 1500-2500 rpm
|0x62
|0x3
|0xA
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xB
|Time at RPM 2500-3500 rpm
|0x62
|0x3
|0xB
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xC
|Time at RPM 3500-4500 rpm
|0x62
|0x3
|0xC
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xD
|Time at RPM 4500-5500 rpm
|0x62
|0x3
|0xD
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xE
|Time at RPM 5500-6500 rpm
|0x62
|0x3
|0xE
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0xF
|Time at RPM 6500-7000 rpm
|0x62
|0x3
|0xF
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x10
|Time at RPM 7000+ rpm
|0x62
|0x3
|0x10
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x11
|Time at KMH 0-30 km/h
|0x62
|0x3
|0x11
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x12
|Time at KMH 30-60 km/h
|0x62
|0x3
|0x12
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x13
|Time at KMH 60-90 km/h
|0x62
|0x3
|0x13
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x14
|Time at KMH 90-120 km/h
|0x62
|0x3
|0x14
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x15
|Time at KMH 120-150 km/h
|0x62
|0x3
|0x15
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x16
|Time at KMH 150-180 km/h
|0x62
|0x3
|0x16
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x17
|Time at KMH 180-210 km/h
|0x62
|0x3
|0x17
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x18
|Time at KMH 210+ km/h
|0x62
|0x3
|0x18
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x1A
|Time at Coolant Temp 105-110 Deg C
|0x62
|0x3
|0x1A
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x1B
|Time at Coolant Temp 110-115 Deg C
|0x62
|0x3
|0x1B
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x1C
|Time at Coolant Temp 115-119 Deg C
|0x62
|0x3
|0x1C
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds
|-
|0x22
|0x3
|0x1D
|Time at Coolant Temp 119+ Deg C
|0x62
|0x3
|0x1D
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x1E
|Max Engine Speed #1
|0x62
|0x3
|0x1E
|RPM1
|RPM2
|RPM3
|RPM4
|
|RPM =  32Bit value of RPM

|-
|0x22
|0x3
|0x1F
|Max Engine Speed #2
|0x62
|0x3
|0x1F
|RPM1
|RPM2
|RPM3
|RPM4
|
|RPM =  32Bit value of RPM

|-
|0x22
|0x3
|0x21
|Max Engine Speed #3
|0x62
|0x3
|0x21
|RPM1
|RPM2
|RPM3
|RPM4
|
|RPM =  32Bit value of RPM

|-
|0x22
|0x3
|0x22
|Max Engine Speed #4
|0x62
|0x3
|0x22
|RPM1
|RPM2
|RPM3
|RPM4
|
|RPM =  32Bit value of RPM

|-
|0x22
|0x3
|0x23
|Max Engine Speed #5
|0x62
|0x3
|0x23
|RPM1
|RPM2
|RPM3
|RPM4
|
|RPM =  32Bit value of RPM



|-
|0x22
|0x3
|0x24
|Max Coolant Temp #1 (at MAX Engine Speed #1)
|0x62
|0x3
|0x24
|TEMP1
|TEMP2
|TEMP3
|TEMP4
|
| (TEMP =  32Bit value) - 14d = Fahrenheit

|-
|0x22
|0x3
|0x25
|Engine Run Timer #1 (at MAX Engine Speed #1)
|0x62
|0x3
|0x25
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x26
|Max Coolant Temp #2 (at MAX Engine Speed #2)
|0x62
|0x3
|0x26
|TEMP1
|TEMP2
|TEMP3
|TEMP4
|
| (TEMP =  32Bit value) - 14d = Fahrenheit

|-
|0x22
|0x3
|0x27
|Engine Run Timer #2 (at MAX Engine Speed #2)
|0x62
|0x3
|0x27
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds


|-
|0x22
|0x3
|0x28
|Max Coolant Temp #3 (at MAX Engine Speed #3)
|0x62
|0x3
|0x28
|TEMP1
|TEMP2
|TEMP3
|TEMP4
|
| (TEMP =  32Bit value) - 14d = Fahrenheit

|-
|0x22
|0x3
|0x29
|Engine Run Timer #3 (at MAX Engine Speed #3)
|0x62
|0x3
|0x29
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds


|-
|0x22
|0x3
|0x2A
|Max Coolant Temp #4 (at MAX Engine Speed #4)
|0x62
|0x3
|0x2A
|TEMP1
|TEMP2
|TEMP3
|TEMP4
|
| (TEMP =  32Bit value) - 14d = Fahrenheit


|-
|0x22
|0x3
|0x2B
|Engine Run Timer #4 (at MAX Engine Speed #4)
|0x62
|0x3
|0x2B
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds


|-
|0x22
|0x3
|0x2C
|Max Coolant Temp #5 (at MAX Engine Speed #5)
|0x62
|0x3
|0x2C
|TEMP1
|TEMP2
|TEMP3
|TEMP4
|
| (TEMP =  32Bit value) - 14d = Fahrenheit

|-
|0x22
|0x3
|0x2E
|Engine Run Timer #5 (at MAX Engine Speed #5)
|0x62
|0x3
|0x2E
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x2F
|Max Vehicle Speed 1
|0x62
|0x3
|0x2F
|KMH1
|KMH2
|
|
|
|KMH =  16Bit value of km/h

|-
|0x22
|0x3
|0x30
|Max Vehicle Speed 2
|0x62
|0x3
|0x30
|KMH1
|KMH2
|
|
|
|KMH =  16Bit value of km/h

|-
|0x22
|0x3
|0x31
|Max Vehicle Speed 3
|0x62
|0x3
|0x31
|KMH1
|KMH2
|
|
|
|KMH =  16Bit value of km/h

|-
|0x22
|0x3
|0x32
|Max Vehicle Speed 4
|0x62
|0x3
|0x32
|KMH1
|KMH2
|
|
|
|KMH =  16Bit value of km/h

|-
|0x22
|0x3
|0x33
|Max Vehicle Speed 5
|0x62
|0x3
|0x33
|KMH1
|KMH2
|
|
|
|KMH =  16Bit value of km/h

|-
|0x22
|0x3
|0x34
|Fastest Standing Start 0-100KMH
|0x62
|0x3
|0x34
|TIME1
|TIME2
|
|
|
|TIME =  16Bit value of 1/10th seconds  (0xFF = never)

|-
|0x22
|0x3
|0x35
|Fastest Standing Start 0-160KMH
|0x62
|0x3
|0x35
|TIME1
|TIME2
|
|
|
|TIME =  16Bit value of 1/10th seconds (0xFF = never)

|-
|0x22
|0x3
|0x36
|Last Standing Start 0-100KMH 
|0x62
|0x3
|0x36
|TIME1
|TIME2
|
|
|
|TIME =  16Bit value of 1/10th seconds (0x00 = never)

|-
|0x22
|0x3
|0x37
|Last Standing Start 0-160KMH
|0x62
|0x3
|0x37
|TIME1
|TIME2
|
|
|
|TIME =  16Bit value of 1/10th seconds (0x00 = never)


|-
|0x22
|0x3
|0x38
|Engine Run Timer overall
|0x62
|0x3
|0x38
|DTMS1
|DTMS2
|DTMS3
|DTMS4
|
|DTMS =  32Bit value of 1/10th seconds

|-
|0x22
|0x3
|0x39
|Total number of Standing Starts
|0x62
|0x3
|0x39
|NUM1
|NUM2
|
|
|
|NUM = 16 Bit counter
|}
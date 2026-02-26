# v0.0.1   TIMER V2.. 

USING COMPONENTS

i)ESP32 C3 Mini
ii)4 Digit Display (TM1637)
iii)RTC (DS3231SN)
iv)4 Switches
v)Resistors(1k,3.3k,6.8k,15k,10k)
vi)Jumper wires

   RTC                             ESP32 C3 MINI
-----------------------------------------------------
i)  VCC-------------------------------->3.3v
ii) GND-------------------------------->Gnd
iii)SDA-------------------------------->GPIO 8
iv) SCL-------------------------------->GPIO 9

4 DIGIT DISPLAY                 ESP32 C3 MINI
--------------------------------------------------
i)VCC--------------------------------->5V
ii)GND-------------------------------->Gnd
iii)DIO------------------------------->GPIO 5
iv)CLK-------------------------------->GPIO 4

         SWITCH LADDER
     ----------------------
3.3V
  |
 [10kΩ]
  |
  +-----> GPIO0 (ADC)
  |
  +--[1kΩ]---SW1---GND
  |
  +--[3.3kΩ]-SW2---GND
  |
  +--[6.8kΩ]-SW3---GND
  |
  +--[15kΩ]--SW4---GND

                  SWITCHES CONNECTION

  Switch Connection Description with ESP32-C3 Interface

The circuit consists of four switches connected through a resistor network powered by a 3.3V supply, interfaced to an ESP32-C3 microcontroller.

Common Node Configuration

i)A 10 kΩ resistor is connected between 3.3V and a common node.
ii)This common node is connected to the analog input pin (GPIO 0) of the ESP32-C3.
iii)The same common node is also connected to one end of each of the four switch-specific resistors.

Individual Switch Connections

Each switch is connected as follows:
Switch 1
A 1 kΩ resistor is connected between Switch 1 and the common node.
The other terminal of Switch 1 is connected to Ground (GND).
Switch 2
A 3.3 kΩ resistor is connected between Switch 2 and the common node.
The other terminal of Switch 2 is connected to Ground (GND).
Switch 3
A 6.8 kΩ resistor is connected between Switch 3 and the common node.
The other terminal of Switch 3 is connected to Ground (GND).
Switch 4
A 15 kΩ resistor is connected between Switch 4 and the common node.
The other terminal of Switch 4 is connected to Ground (GND).

Working Principle

The 10 kΩ resistor acts as a pull-up resistor.
When no switch is pressed, the analog pin (GPIO 0) reads approximately 3.3V.
When a switch is pressed, a voltage divider is formed between:
The 10 kΩ pull-up resistor
The respective switch resistor (1 kΩ, 3.3 kΩ, 6.8 kΩ, or 15 kΩ)
Each switch press produces a unique analog voltage level at GPIO 0.
The ESP32-C3 identifies the pressed switch by reading the corresponding analog voltage value.

Vout=3.3V×Rswitch
	        --------
          Rswitch+10k​

Full Combined Diagram​

                      ESP32-C3 MINI
                  -----------------------
                 |                       |
                 | GPIO0  <---- Switch Ladder
                 | GPIO4  <---- TM1637 CLK
                 | GPIO5  <---- TM1637 DIO
                 | GPIO8  <---- RTC SDA
                 | GPIO9  <---- RTC SCL
                 | 3.3V   ----> RTC VCC
                 | 5V     ----> TM1637 VCC
                 | GND    ----> ALL GND
                 |_______________________|

	​


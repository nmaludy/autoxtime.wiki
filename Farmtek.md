Time stamp is a 10 digit integer value with 0.125 us resolution

Time stamp value constantly increments for up to 74 hours of continuous operation

4800 baud

8 data bits, no parity, 1 start, 1 stop

13 byte fixed format message

 

First character is either B or R  (although some modes of the Polaris unit may also give you a S and F, Start finish)

 

2 signals are sent when an object passes completely through a light beam.

 

The beam break timestamp of the is sent with "B"

then the beam restore timestamp is sent with "R"

 

The 2nd character is a number 1-4 representing the eye number

 

Character 3-12 is a integer of the current "time" of the Polaris box when the signal is received from the eye

 

Character 13 is a carriage return. which is ASCII decimal (13) or hex "D"

 

Note, this time is not in seconds.  this timer runs at a .125 micro second tic.  need to divide this number by 8000 to get seconds.  Recommend that the math is done on the original/raw time stamp values to get the delta time, then convert this time to seconds (divide by 8000) to eliminate any rounding issues.

 

The Polaris base unit uses a temperature compensated crystal oscillator that is calibrated by Farmtek prior to shipment. i.e the timing is quite accurate.  Please don't do the math in incorrect order (example above) to avoid rounding issues and preserve the accuracy of the equipment. 

[timestamp_spec.pdf](https://github.com/nmaludy/autoxtime/blob/main/images/timestamp_spec.pdf)

Sample data: [farmtek_output.log](https://github.com/nmaludy/autoxtime/blob/main/data/farmtek_output.log)

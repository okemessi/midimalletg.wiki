MIDI controller numbers are extended for internal system configuration as shown below. Extended (CC# > 127) controllers are ONLY for internal processing and CANNOT be transmitted as MIDI messages.
# Controller numbers
|CC#|Messages|action|(note)|
|---|---|---|---|
|00-7F|MIDI CC|set & send|
||
|A0|Polyphonic Key Pressure note|set & send|
|A1|”|set|
|A2|Polyphonic Key Pressure note value|set & send|
|A3|”|set|
||
|B0|Channel|set|
|B1|Max. Velocity|set|
|B2|Min. Velocity|set|
|B3|Max. input level|set|
|B4|Min. input level|set|
|B5|Curve select|set|(optional)
|B6|Note-on length MSB|set|(7bitx2)
|B7|Note-on length LSB|set|
|B8|Octave|set|()
||
|C0|Program Change|set & send|
||
|D0|Channel Key Pressure|set & send|
||
|E0|Pitch Bend MSB|set & send|
|E1|”|set|
|E2|Pitch Bend LSB|set & send|
|E3|”|set|
||
|F0|Pregain|set|(0 x to 4 x) |
|F1|Wait time|set|(ms)|
|F2|Reject time|set|4 x ms|
|F3|Crosstalk %|set|

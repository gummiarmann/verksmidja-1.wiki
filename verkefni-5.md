* 5.1 Pushbutton (Digital Input) (2%)
 * * Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)? **svar:** **Þá verður ljósið kveikt**
 * * Afhverju þarf pinni 2 að vera tengdur við jörð? **svar:** **annars verpur það floaing state**
 * * Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt. **svar:** **[Kóðinn](https://github.com/gummiarmann/verksmidja-1/blob/master/verk%205%20code)** og **[videóið](https://youtu.be/OSGcnt0KGac)**
* 5.2 Potentiometer (Analog Input)(2%)
 * * Arduino er með 10 bita analog to digital converter (ADC). 1 Hvernig virkar ADC og 2 hvaða gildi er verið að vinna með? **svar 1:** **ADC er kerfi sem breytir analog signali yfir í digital signal**
**svar 2:** **gildin úr potentialmetrinum**
 * * Hvað gerist ef við tengjum digital skynjara við analog pinna?
**svar:** ****
* 5.3 Using the Serial Monitor (2%)
 * * 1 Hvað þýðir 9600 baud í Serial.begin(9600) og 2 hvað gerist ef þú breytir gildinu?
* 5.4 Photoresistor (Analog Input) (2%)
 * * Útskýrðu færibreyturnar og gildin í map fallinu. 
Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
* 5.5 Ultrasonic Distance Sensor (2%)
 * * Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
 * * Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);
* 5.6 Project 5: Mood Cue (servo motor) (2.5%)
 * * Hvers vegna þarf að nota rafþéttir (e. capacitor) og hvað ber að varast við notkun þeirra?
 * * Afhverju snýst servo motor venjulega aðeins í hálfhring (180 gráður) en ekki í heilan hring (360 gráður)?
* 5.7 Project 6: Light Theremin (hátalari og ljósviðnám) (2.5%)
 * * Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
 * * Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.
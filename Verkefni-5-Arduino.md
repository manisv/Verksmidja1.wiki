* 5.1 Pushbutton (Digital input)
   1. Það mun láta ljósið loga endalaust skiptir ekki máli ef þú ýttir á takan.
   2. Svo að straumurinn getur farið einhvert og tenginguinn virki.
   3. [Kóði](https://github.com/manisv/Verksmidja1/blob/master/pushbutton_digital_input_1.ino)
   * [Video](https://drive.google.com/open?id=1E-yJ57pRWjJM9RDef-oLc45BpdfDIqZI)
* 5.2
  1. Það breyttir frá Analog intak í digital intak og sendir stöðugt í gegn og þú getur breytt styrknum á því.
  2. ADC tekur ákveðin straum breyttir honum í eitthvað gildi 10 bita ADC getur fundið 1024 einstök gildi.
   * [Video](https://drive.google.com/file/d/1DuvaMIh4WcEVZQmcWaRaw-0gJFEpqsEG/view)

* 5.3
  1. baud er bit hraði, sem er hve mörg bit það tekur á sekúndu, ef að bit hraðinn er ekki sama og það sem tengist við analog-ið þá virkar það ekki

* 5.4
  1. AnalogWrite er 8-bit, svo það getur bara fengið hluti frá 0-255

* 5.5
  1. 
  2.    pulsein() býður eftir t.d. HIGH straum, svo það býður eftir að straumurinn verður LOW, svo HIGH, telur hve lengi það er HIGH, svo verður LOW aftur, ef að það verður ekki LOW aftur fyrir timeoutið þá skilar það inn 0, timeout er þá hve lengi það bíður fyrir LOW aftur áður en það annaðhvort skilar inn 0 eða skilar inn venjulega inputinu`*.
* "Video"

* 5.6
  1. Rafþéttirnir jafna spennuna við upphafs hreyfingu á servo motor það þarf að passa sig að tengja hann annars getur rafþéttirinn eyðilagst.
  2. Servó mótor er ákveðin tegund mótor sem hefur upphaf og enda punkt það er hægt að segja honum hvenær hann á að stoppa

* 5.7
  1. Duty Cycle segir um hlutfall tíðninar frá arduino-inu, það er með ákveðin tíðni (segjum 500hz) og það getur gefið t.d. 50% af því (sem er þá 250hz)
  2. Hertz mælir tíðni sveifla, t.d. ljós/hljóð-tíðni









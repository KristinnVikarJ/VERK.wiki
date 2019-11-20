# 5.1

1. þá helst ljósið á, því arduino inputtið er tengt beint við 5V.
2. til að klára hringrásina.
3. 
```c
int buttonState = 0;

void setup()
{
  pinMode(2, INPUT);
  pinMode(13, OUTPUT);
}

void loop()
{
  // read the state of the pushbutton
  buttonState = digitalRead(2);
  // check if pushbutton is pressed. if it is, the
  // button state is HIGH
  if (buttonState == LOW) {
    digitalWrite(13, HIGH);
  } else {
    digitalWrite(13, LOW);
  }
  delay(10); // Delay a little bit to improve simulation performance
}
```

# 5.2

1. ADC breytir analog input í 10 bita tölu, tala á milli 0 og 1023
2. Það myndi ekki virka því digital getur bara verið já eða nei en analog er tala á milli 0 og 1023

# 5.3
1. Það er hversu mörg bit per second. Ef það er of hratt les það hraðar en upplýsingarnar koma inn svo það koma oddar, en ef það er of hægt festist.

# 5.4
1. það mappar töluna í 8 bita tölu á milli 0 og 255, inputtið er 10 bitar en outputtið 8 bitarog þarf þess vegna að vera breytt í 8 bita.
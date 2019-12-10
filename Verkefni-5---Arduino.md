# 5.1

1. þá helst ljósið á, því arduino inputtið er tengt beint við 5V, sem þýðir að stateið getur aldrei verið 0V (Ground).
2. Svo að inputtið getur verið 0V eða Ground þegar takkinn er ekki ýttur á.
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
2. Það les töluna sem 228 (OFF) eða 1023 (ON)

# 5.3
1. Það er hversu mörg bit per second. Ef það er ekki sent á sama hraða og það er lesið þá enda upplýsingarnar ónýtar.

# 5.4
1. það mappar töluna í 8 bita tölu á milli 0 og 255, inputtið er 10 bitar en outputtið 8 bitarog þarf þess vegna að vera breytt í 8 bita.
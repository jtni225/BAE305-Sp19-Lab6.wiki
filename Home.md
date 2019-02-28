# Lab 6 - Simple Robot Sensing and Movement

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary

# Materials

# Assembly Procedures

# Test Equipment

# Test Procedures
```
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the analog input from the left sensor on pin A4:
  float LeftsensorValue = analogRead(A4);
  // read the analog input from the right sensor on pin A5:
  float RightsensorValue = analogRead(A5);

  // if the left sensor voltage is greater than 3.5V
  if (LeftsensorValue * 5 / 1024.0 >= 3.5)
  {
    Serial.print("X: ");   // then print "X: "
  }
  else
  {
    Serial.print("O: ");   // if not then print "O: "
  }

  // print out the left sensor voltage:
  Serial.print(LeftsensorValue * 5 / 1024.0);

  Serial.print("V\t");    // print "V" and a tab

  // if the right sensor voltage is greater than 3.5V:
  if (RightsensorValue * 5 / 1024.0 >= 3.5)
  { 
    Serial.print("X: ");  // then print "X: "
  }
  else
  {
    Serial.print("O: ");  // if not then print "O: "
  }

  // print out the right sensor voltage:
  Serial.print(RightsensorValue * 5 / 1024.0);

  Serial.println("V");  // print "V"

  delay(1000);  // delay in between reads for stability, 1 second
}
```
# Test Results

# Discussion

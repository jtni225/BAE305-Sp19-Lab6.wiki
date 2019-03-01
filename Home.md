# Lab 6 - Simple Robot Sensing and Movement

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
This lab required us to apply basic circuit knowledge and coding skills to control our robot. After calibrating the sensors, we programmed our robot to drive a variety of different paths at three different speeds. We demonstrated our robot's ability to move forward, backwards, turn, and change speed. 
# Materials
* Lab Robot (Same setup as previous labs)
* Arduino
* Black Tape
# Assembly Procedures
The assembly of this lab is almost identical to Lab 5. The goal is to use arduino to program the robot to follow a curved line of black tape, turn around, and start following the line again. This required writing an arduino code to read values from the sensors and steer the robot based on the values and uploading it to the robot. The code is outlined in the Test Procedure section.    
# Test Equipment
* Black Tape
* Light Sensors
# Test Procedures
The following procedures were followed for this lab.
1. The Digital Multimeter was used to measure the voltage across each of the light sensors when they were subjected to ambient lights, a flashlight, and being covered. The resulting voltages were then recorded.
2. The Digital Multimeter was then used to measure the voltage across each of the light sensors as they were placed over the white tiles and the black electrical tape. The resulting voltages were then recorded.
3. The following code was then written in Arduino in order to read the input signal from each light sensor and print the voltages across each sensor in the serial monitor.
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

  // print out the left sensor voltage:
  Serial.print(LeftsensorValue * 5 / 1024.0);
  Serial.print("V\t");    // print "V" and a tab
  // print out the right sensor voltage:
  Serial.print(RightsensorValue * 5 / 1024.0);
  Serial.println("V");  // print "V"

  delay(1000);  // delay in between reads for stability, 1 second
}
```
4. The above code was then updated to print "X:" before the voltage in the serial monitor if the sensor was over the black electrical tape and print "O:" if the sensor was over the tile. This was accomplished utilizing the voltages found from the multimeter measurements. The voltage across each sensor was higher when over the dark colored electrical tape than the light colored tile. Therefore, a threshold voltage was determined, 4.5V, and if a higher voltage was read the robot can determine it is over the electrical tape.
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

  // if the left sensor voltage is greater than 4.5V
  if (LeftsensorValue * 5 / 1024.0 >= 4.5)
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

  // if the right sensor voltage is greater than 4.5V:
  if (RightsensorValue * 5 / 1024.0 >= 4.5)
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
5. The following code was then created to drive the motors allowing to robot to move forward at a constant speed. This speed was adjusted by increasing and decreasing the PWM output to each motor. The robot was then tested at three varying speeds:
* Low: PWM = 127
* Medium: PWM = 191
* High: PWM = 255
```
void setup() {
  // set pins 2, 3, 5, 6, and 7 as outputs:
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
}

void loop() {
  // turn on standby of H-bridge allowing it to function:
  digitalWrite(3, HIGH);
  // adjusts PWM on pin 5 to set speed of driver motor:
  analogWrite(5, 127);
  // adjusts PWM on pin 6 to set speed of passenger motor:
  analogWrite(6, 127);
  // set pin 2 high to set driver motor forward:
  digitalWrite(2, HIGH);
  // set pin 7 high to set passenger motor forward:
  digitalWrite(7, HIGH);
}
```
6. It was then determined how long it would take the robot to travel ten feet at each of the three speeds above and the results were recorded.
7. A program was then created in Arduino to have the robot drive in a square. This was accomplished by having both motors move forward at the same speed for a set time, 2 seconds, then have the right motor stop and the left motor to keep running for long enough to have the robot turn right ninety degrees, about 1.25 seconds. The code created is shown below.
```
void setup() {
  // set pins 2, 3, 5, 6, and 7 as outputs:
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
}

void loop() {
  // turn on standby of H-bridge allowing it to function:
  digitalWrite(3, HIGH);
  // adjusts PWM on pin 5 to set speed of driver motor:
  analogWrite(5, 127);
  // adjusts PWM on pin 6 to set speed of passenger motor:
  analogWrite(6, 127);
  // set pin 2 high to set driver motor forward:
  digitalWrite(2, HIGH);
  // set pin 7 high to set passenger motor forward:
  digitalWrite(7, HIGH);
  // pause loop allowing motors to run for 2 seconds:
  delay(2000);
  // set pin 7 low to stop passenger motor from moving forward:
  digitalWrite(7, LOW);
  // pause loop allowing robot to turn for 1.25 seconds:
  delay(1250)
}
```
8. Using the results from determining how long it would take the robot to move ten feet a program was written to have the robot move forward ten feet and then reverse back ten feet. This was accomplished by setting both motors to move forward at the same speed for a set amount of time, 8 seconds, stop, reverse for the same amount of time, stop and loop back through. The code created is shown below.
```
void setup() {
  // set pins 2-8 as outputs:
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop() {
  // turn on standby of H-bridge allowing it to function:
  digitalWrite(3, HIGH);
  // adjusts PWM on pin 5 to set speed of driver motor:
  analogWrite(5, 191);
  // adjusts PWM on pin 6 to set speed of passenger motor:
  analogWrite(6, 191);
  // read voltage across both light sensors
  float LeftsensorValue = analogRead(A4);
  float RightsensorValue = analogRead(A5);

  // set both driver and passenger motors to move forward:
  digitalWrite(7, LOW);
  digitalWrite(2, LOW);
  // pause loop allowing motors to run for 8 seconds:
  delay(8000);
  // set both driver and passenger motors to stop moving forward:
  digitalWrite(7, LOW);
  digitalWrite(2, LOW);
  // pause loop allowing motors to rest for 1 second:
  delay(1000);
  // set both driver and passenger motors to reverse:
  digitalWrite(8, HIGH);
  digitalWrite(4, HIGH);
  // pause loop allowing motors to run for 8 seconds:
  delay(8000);
  // set both driver and passenger motors to stop reversing:
  digitalWrite(8, LOW);
  digitalWrite(4, LOW);
  // pause loop allowing motors to rest for 1 second:
  delay(1000);
}
```
9. Finally, a program was created to the the robot stop when it drives over a piece of electrical tape. This was accomplished by having both motors move forward at the same speed and when the light sensor voltage reading was above the threshold that indicated the robot was over a piece of electrical tape, 4.5V, the corresponding motor would stop. So if the driver light sensor was reading higher than 4.5V the driver motor would stop moving forward. The  code created is shown below.
```
void setup() {
  // set pins 2, 3, 5, 6, and 7 as outputs:
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
}

void loop() {
  // turn on standby of H-bridge allowing it to function:
  digitalWrite(3, HIGH);
  // adjusts PWM on pin 5 to set speed of driver motor:
  analogWrite(5, 100);
  // adjusts PWM on pin 6 to set speed of passenger motor:
  analogWrite(6, 100);
  // read voltage across both light sensors
  float LeftsensorValue = analogRead(A4);
  float RightsensorValue = analogRead(A5);

  // if driver sensor voltage is greater then the threshold voltage, 4.5V
  if (LeftsensorValue * 5 / 1024.0 >= 4.5)
  {
    digitalWrite(2, LOW); // stop the driver motor
  }
  else
  {
    digitalWrite(2, HIGH);  // if not turn on the driver motor
  }
  // if passenger sensor voltage is greater then the threshold voltage, 4.5V
  if (RightsensorValue * 5 / 1024.0 >= 4.5)
  {
    digitalWrite(7, LOW); // stop the passenger motor
  }
  else
  {
    digitalWrite(7, HIGH);  // if not turn on the passenger motor
  }
}
```
# Test Results
No results taken.

# Discussion
Determining our threshold voltage for the sensors was the first important decision of this lab. Voltage outputs for each sensor were measured separately. We determined 4.5V to be an appropriate value to differentiate between the white floor and black tape. Another important consideration when doing this lab was the speed of the robot. If the robot moved too slow, it would get caught on the floor or the wheels would slip. If it moved too fast, the turns were out of control and the robot veered off path very quickly. We ran test trials to determine an appropriate speed at which to complete the lab exercises. 
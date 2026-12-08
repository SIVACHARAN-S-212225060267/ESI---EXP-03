# ESI---EXP-03

# EXP 03 – IMPLEMENTATION OF AN AUTOMATIC MOTION-ACTIVATED SECURITY SYSTEM USING A PIR SENSOR

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To detect motion using a PIR sensor connected to an Arduino Uno and turn on an LED when motion is sensed.

## HARDWARE / SOFTWARE TOOLS REQUIRED
1. Arduino Uno R3 – 1
2. PIR sensor – 1
3. LED (built-in on pin 13) – 1
4. 220 Ω resistor – 1 (only if an external LED is used)
5. Breadboard – 1
6. Jumper wires – as required
7. USB cable – 1
8. Computer with Tinkercad or Arduino IDE

## THEORY
A Passive Infrared (PIR) sensor detects motion by sensing changes in the infrared radiation given off by warm objects such as the human body. It contains two pyroelectric elements behind a Fresnel lens. When a warm object moves across its field of view, the infrared level on the two elements changes, and the sensor drives its output pin HIGH.

PIR sensors are cheap, use very little power and are easy to connect to a microcontroller, so they are common in security alarms, automatic lighting and surveillance systems. The sensor has three pins: VCC, GND and OUT. OUT stays LOW when there is no motion and goes HIGH when motion is detected.

In this experiment, VCC is connected to the Arduino 5V pin, GND to ground and OUT to digital pin 7. The Arduino keeps reading pin 7. When it reads HIGH, it turns on the LED on pin 13 and prints "Motion Detected"; otherwise it turns the LED off and prints "No Motion".

## PROCEDURE
### Step 1: Set up Tinkercad
1. Log in to https://www.tinkercad.com.
2. Go to **Circuits → Create New Circuit**.

### Step 2: Add components
1. Drag an Arduino Uno R3 into the workspace.
2. Add a PIR sensor.
3. Optionally add an external LED with a 220 Ω resistor.

### Step 3: Make the connections
1. PIR VCC → Arduino 5V
2. PIR GND → Arduino GND
3. PIR OUT → Arduino digital pin 7
4. External LED (optional): anode → pin 13 through 220 Ω, cathode → GND

### Step 4: Write the code
1. Click **Code** and switch to **Text** mode.
2. Type the program given below.

### Step 5: Simulate
1. Click **Start Simulation**.
2. Move the motion object into the sensor's range and check that the LED turns ON, and OFF when the object leaves.

### Step 6: Troubleshoot
1. Recheck the wiring and code if the LED does not respond.
2. Reposition the object or sensor if motion is not detected.

### Step 7: Save
1. Stop the simulation and click **Save**.

## PROGRAM
```cpp
int ledPin = 13;
int inPin = 7;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
  pinMode(inPin, INPUT);
}

void loop() {
  int val = digitalRead(inPin);

  if (val == HIGH) {
    digitalWrite(ledPin, HIGH);
    Serial.println("Motion Detected");
  } else {
    digitalWrite(ledPin, LOW);
    Serial.println("No Motion");
  }

  delay(100);
}
```

## OUTPUT
<img width="1015" height="485" alt="Output" src="https://github.com/user-attachments/assets/7e40e54a-0c0d-4db6-8243-45c90d95edbd" />

## RESULT
The PIR sensor detected motion and the Arduino turned on the LED. The LED stayed off when there was no motion, confirming that the circuit and program work correctly.

# Arduino Tasks – Suggested Solutions

This file contains one possible Arduino solution for each task described in this repository.

## Variable Tasks

### Task 1 – Smart Office Status Indicator

```cpp
// Task 1: Smart Office Status Indicator
const int greenLedPin = 12;
const int redLedPin = 13;

String officeStatus = "READY";

void setup() {
  pinMode(greenLedPin, OUTPUT);
  pinMode(redLedPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // READY state
  officeStatus = "READY";
  digitalWrite(greenLedPin, HIGH);
  digitalWrite(redLedPin, LOW);
  Serial.println("System Status: " + officeStatus);
  delay(3000);

  // BUSY state
  officeStatus = "BUSY";
  digitalWrite(greenLedPin, LOW);
  digitalWrite(redLedPin, HIGH);
  Serial.println("System Status: " + officeStatus);
  delay(3000);
}
```

### Task 2 – LED Sequence Controller

```cpp
// Task 2: LED Sequence Controller
const int ledPurple = 12;
const int ledYellow = 13;
const int ledGreen = 14;

const int stepDelay = 400;

void setup() {
  pinMode(ledPurple, OUTPUT);
  pinMode(ledYellow, OUTPUT);
  pinMode(ledGreen, OUTPUT);
}

void loop() {
  // ON one-by-one
  digitalWrite(ledPurple, HIGH);
  delay(stepDelay);

  digitalWrite(ledYellow, HIGH);
  delay(stepDelay);

  digitalWrite(ledGreen, HIGH);
  delay(stepDelay);

  // OFF in reverse
  digitalWrite(ledGreen, LOW);
  delay(stepDelay);

  digitalWrite(ledYellow, LOW);
  delay(stepDelay);

  digitalWrite(ledPurple, LOW);
  delay(stepDelay);
}
```

## Function Tasks

### Task 1 – Smart Event Lighting Controller

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void welcomeFlash(int repeatCount) {
  for (int i = 0; i < repeatCount; i++) {
    digitalWrite(ledPin, HIGH);
    delay(1000);
    digitalWrite(ledPin, LOW);
    delay(1000);
  }
}

void warningBlink(int repeatCount, int speedMs) {
  for (int i = 0; i < repeatCount; i++) {
    digitalWrite(ledPin, HIGH);
    delay(speedMs);
    digitalWrite(ledPin, LOW);
    delay(speedMs);
  }
}

void celebrationRapidFlash(int repeatCount, int speedMs) {
  for (int i = 0; i < repeatCount; i++) {
    digitalWrite(ledPin, HIGH);
    delay(speedMs);
    digitalWrite(ledPin, LOW);
    delay(speedMs);
  }
}

void loop() {
  welcomeFlash(3);
  warningBlink(5, 200);
  celebrationRapidFlash(10, 100);
  delay(1000);
}
```

### Task 2 – Emergency Signal Device (SOS)

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void dot() {
  digitalWrite(ledPin, HIGH);
  delay(200);
  digitalWrite(ledPin, LOW);
  delay(200);
}

void dash() {
  digitalWrite(ledPin, HIGH);
  delay(600);
  digitalWrite(ledPin, LOW);
  delay(200);
}

void sendSOS() {
  // S = ...
  dot();
  dot();
  dot();

  // O = ---
  dash();
  dash();
  dash();

  // S = ...
  dot();
  dot();
  dot();

  delay(1000);
}

void loop() {
  sendSOS();
}
```

### Task 3 – Adjustable Warning Light

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void warningBlink(int speed) {
  digitalWrite(ledPin, HIGH);
  delay(speed);
  digitalWrite(ledPin, LOW);
  delay(speed);
}

void loop() {
  warningBlink(1000); // slow
  warningBlink(300);  // medium
  warningBlink(100);  // critical
}
```

### Task 4 – Smart Beacon Pattern Controller

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void beaconPattern(int blinkCount, int onMs, int offMs, int cyclePauseMs) {
  for (int i = 0; i < blinkCount; i++) {
    digitalWrite(ledPin, HIGH);
    delay(onMs);
    digitalWrite(ledPin, LOW);
    delay(offMs);
  }
  delay(cyclePauseMs);
}

void loop() {
  // calm mode
  beaconPattern(2, 400, 400, 800);

  // alert mode
  beaconPattern(4, 200, 200, 500);

  // emergency mode
  beaconPattern(8, 80, 80, 1000);
}
```

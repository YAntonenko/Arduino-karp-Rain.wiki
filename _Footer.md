### Code:
// C++ code
//
#include <Servo.h>

Servo myServo;

int const potPin = A0;
int potVal;
int angle;

void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
  myServo.atach(9);
  Serial.begin(9600);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
  potVal = analogRead(potPin);
  Serial.print(“potVal: “);
  Serial.print(potVal);
  angle = map(potVal, 0, 1023, 0, 179);
  Serial.print(“, angle: “);
  Serial.println(angle);
  myServo.write(angle);
  delay(15);
}


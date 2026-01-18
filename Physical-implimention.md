SPRINT 1

https://github.com/user-attachments/assets/245d2ff4-d262-41b8-bab8-ec22f176cff6


SPRINT 2

https://github.com/user-attachments/assets/07fc7ebc-f557-49dc-915d-035e19c4df7b

code
#include <Arduino.h>
#include <ESP32Servo.h>

Servo servoRadar;
Servo servoTrigger;


const int servoRadarPin = 13;
const int servoTriggerPin = 12;
const int trigPin = 5;
const int echoPin = 4;


long duration;
float distance;


float radarPos = 0;
float radarStep = 0.9;
int radarDir = 1;

bool radarStopped = false;
bool triggerFired = false;   

void setup() 
{
  Serial.begin(115200);

  servoRadar.setPeriodHertz(50);
  servoTrigger.setPeriodHertz(50);

  servoRadar.attach(servoRadarPin, 500, 2400);
  servoTrigger.attach(servoTriggerPin, 500, 2400);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  digitalWrite(trigPin, LOW);

  
  servoRadar.write(0);
  servoTrigger.write(90);   

  Serial.println("Radar + Auto Trigger system started");
}


float getDistance() 
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(5);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 50000);
  if (duration == 0) return -1;

  return (duration * 0.0343) / 2.0;
}

void loop()
 {

  distance = getDistance();

  if (distance > 0) 
{
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
  }
 else 
{
    Serial.println("No echo");
  }

  
  if (distance > 0 && distance <= 30) 
{
    radarStopped = true;

    
    if (!triggerFired)
 {
      servoTrigger.write(180);   
      triggerFired = true;
    }

  }
 else
 {
    radarStopped = false;

    
    servoTrigger.write(90);      
    triggerFired = false;
  }

  
  if (!radarStopped) {
    radarPos += radarDir * radarStep;

    if (radarPos >= 180) radarDir = -1;
    if (radarPos <= 0) radarDir = 1;

    servoRadar.write(radarPos);
  }

  delay(40);
}







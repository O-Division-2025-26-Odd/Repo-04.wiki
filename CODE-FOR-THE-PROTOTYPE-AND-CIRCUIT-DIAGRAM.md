#include <Arduino.h>
#include <ESP32Servo.h>

// -------- Servo Objects --------
Servo servoRadar;
Servo servoTrigger;

// -------- Pin Assignments --------
const int servoRadarPin   = 13;
const int servoTriggerPin = 12;
const int trigPin = 5;
const int echoPin = 4;

// -------- Variables --------
long duration;
float distance;

// Radar sweep variables
float radarPos  = 0;
float radarStep = 0.9;
int radarDir    = 1;

bool radarStopped = false;
bool triggerFired = false;   // prevents repeat firing

void setup() {
  Serial.begin(115200);

  servoRadar.setPeriodHertz(50);
  servoTrigger.setPeriodHertz(50);

  servoRadar.attach(servoRadarPin, 500, 2400);
  servoTrigger.attach(servoTriggerPin, 500, 2400);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  digitalWrite(trigPin, LOW);

  // Initial positions
  servoRadar.write(0);
  servoTrigger.write(90);   // Trigger OFF position

  Serial.println("Radar + Auto Trigger (25 cm range) started");
}

// -------- Distance Measurement Function --------
float getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(5);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 50000); // timeout 50 ms
  if (duration == 0) return -1;

  return (duration * 0.0343) / 2.0; // cm
}

void loop() {

  distance = getDistance();

  if (distance > 0) {
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
  } else {
    Serial.println("No echo");
  }

  // -------- Detection Logic (25 cm) --------
  if (distance > 0 && distance <= 25) {
    radarStopped = true;

    // Fire trigger ONLY once
    if (!triggerFired) {
      servoTrigger.write(180);   // Fire trigger
      triggerFired = true;
    }

  } else {
    radarStopped = false;

    // Reset trigger
    servoTrigger.write(90);
    triggerFired = false;
  }

  // -------- Radar Servo Sweep --------
  if (!radarStopped) {
    radarPos += radarDir * radarStep;

    if (radarPos >= 180) radarDir = -1;
    if (radarPos <= 0)   radarDir = 1;

    servoRadar.write(radarPos);
  }

  delay(40);
}#include <WiFi.h>
#include <WebServer.h>

/* MOTOR PINS */
#define IN1 27
#define IN2 26
#define ENA 14

#define IN3 25
#define IN4 33
#define ENB 32

WebServer server(80);

/* WiFi Credentials */
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

/* MOTOR FUNCTIONS */
void stopCar() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void backward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void left() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void right() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

/* WEB PAGE */
String htmlPage() {
  return R"rawliteral(
  <html>
  <head>
    <title>ESP32 CAR</title>
    <style>
      body { font-family: Arial; text-align:center; }
      button { padding:20px; margin:10px; font-size:20px; }
    </style>
  </head>
  <body>
    <h2>ESP32 WiFi Car</h2>
    <button onclick="fetch('/forward')">FORWARD</button><br>
    <button onclick="fetch('/left')">LEFT</button>
    <button onclick="fetch('/stop')">STOP</button>
    <button onclick="fetch('/right')">RIGHT</button><br>
    <button onclick="fetch('/backward')">BACKWARD</button>
  </body>
  </html>
  )rawliteral";
}

void setup() {
  Serial.begin(115200);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  analogWrite(ENA, 200);
  analogWrite(ENB, 200);

  stopCar();

  WiFi.begin(ssid, password);
  Serial.print("Connecting");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nCONNECTED");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());

  server.on("/", []() {
    server.send(200, "text/html", htmlPage());
  });

  server.on("/forward", []() {
    forward();
    server.send(200, "text/plain", "FORWARD");
  });

  server.on("/backward", []() {
    backward();
    server.send(200, "text/plain", "BACKWARD");
  });

  server.on("/left", []() {
    left();
    server.send(200, "text/plain", "LEFT");
  });

  server.on("/right", []() {
    right();
    server.send(200, "text/plain", "RIGHT");
  });

  server.on("/stop", []() {
    stopCar();
    server.send(200, "text/plain", "STOP");
  });

  server.begin();
}

void loop() {
  server.handleClient();
}
<img width="1536" height="1024" alt="ChatGPT Image Jan 18, 2026, 11_18_14 PM" src="https://github.com/user-attachments/assets/53b7b9ba-aa2e-4fc4-8569-2ad3b2d34edc" />

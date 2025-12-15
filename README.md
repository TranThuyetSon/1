#define BLYNK_PRINT Serial

#define BLYNK_TEMPLATE_ID "TMPL6s7KnzdEm"
#define BLYNK_TEMPLATE_NAME "ESP32 4Relay"
#define BLYNK_AUTH_TOKEN "IjeJwJzziC0YV136z2h4wEjTpREQZGd8"

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

// WiFi của bạn
char ssid[] = "Chuot Chit T3";
char pass[] = "0988837579";

// Relay pins (AN TOÀN)
#define RELAY1 26
#define RELAY2 27
#define RELAY3 25
#define RELAY4 33

// Relay module ACTIVE LOW
#define RELAY_ON  LOW
#define RELAY_OFF HIGH

// Blynk buttons
BLYNK_WRITE(V0) {
  digitalWrite(RELAY1, param.asInt() ? RELAY_ON : RELAY_OFF);
}

BLYNK_WRITE(V1) {
  digitalWrite(RELAY2, param.asInt() ? RELAY_ON : RELAY_OFF);
}

BLYNK_WRITE(V2) {
  digitalWrite(RELAY3, param.asInt() ? RELAY_ON : RELAY_OFF);
}

BLYNK_WRITE(V3) {
  digitalWrite(RELAY4, param.asInt() ? RELAY_ON : RELAY_OFF);
}

void setup() {
  Serial.begin(115200);

  pinMode(RELAY1, OUTPUT);
  pinMode(RELAY2, OUTPUT);
  pinMode(RELAY3, OUTPUT);
  pinMode(RELAY4, OUTPUT);

  // Tắt relay khi khởi động
  digitalWrite(RELAY1, RELAY_OFF);
  digitalWrite(RELAY2, RELAY_OFF);
  digitalWrite(RELAY3, RELAY_OFF);
  digitalWrite(RELAY4, RELAY_OFF);

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop() {
  Blynk.run();
}

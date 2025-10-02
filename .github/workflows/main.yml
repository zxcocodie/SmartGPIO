#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

const char* ssid = "x";
const char* password = "11111111";
const uint8_t pins[] = {5, 4, 14, 12, 13};
ESP8266WebServer server(80);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  for (uint8_t i=0;i<5;i++){pinMode(pins[i], OUTPUT); digitalWrite(pins[i], LOW);}
  server.begin();
}

void loop() {server.handleClient();}

# Fire-Base
Deployment and Validation of a Global IoT Alert &amp; Monitoring System
#include <ESP8266WiFi.h>
#include <FirebaseESP8266.h>

// Replace with your WiFi credentials
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// Replace with your Firebase project details
#define FIREBASE_HOST "your-project-id.firebaseio.com"
#define FIREBASE_AUTH "your-database-secret-or-token"

FirebaseData firebaseData;

int ledPin = D1; // GPIO pin where LED is connected

void setup() {
  Serial.begin(115200);
  pinMode(ledPin, OUTPUT);

  // Connect to WiFi
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("Connected!");

  // Connect to Firebase
  Firebase.begin(FIREBASE_HOST, FIREBASE_AUTH);
  Firebase.reconnectWiFi(true);
}

void loop() {
  // Read value from Firebase (e.g., /LED/status)
  if (Firebase.getBool(firebaseData, "/LED/status")) {
    if (firebaseData.boolData()) {
      digitalWrite(ledPin, HIGH); // LED ON
      Serial.println("LED ON");
    } else {
      digitalWrite(ledPin, LOW); // LED OFF
      Serial.println("LED OFF");
    }
  } else {
    Serial.println("Failed to get data from Firebase");
    Serial.println(firebaseData.errorReason());
  }

  delay(1000); // Check every second
}

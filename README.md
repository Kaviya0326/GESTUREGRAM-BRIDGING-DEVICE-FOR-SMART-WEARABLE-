#include <Arduino.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <TinyGPS++.h>

// LCD (16x2 I2C)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// GPS and GSM on Arduino Mega (use SoftwareSerial on UNO)
TinyGPSPlus gps;

#define SOS_PIN 4         // SOS button
#define FLEX1 A0          // Flex sensors
#define FLEX2 A1
#define FLEX3 A2
#define FLEX4 A3

// Phone number
String phone = "+911234567890";  

// Coordinates
double lat = 0.0, lon = 0.0;

// ============= FUNCTIONS =================
void sendSMS(String msg) {
  Serial2.println("AT+CMGF=1"); delay(500);
  Serial2.print("AT+CMGS=\""); 
  Serial2.print(phone);
  Serial2.println("\"");
  delay(500);
  Serial2.print(msg);
  Serial2.write(26);  // Ctrl+Z
  delay(2000);
}

void readGPS() {
  while (Serial1.available()) {
    gps.encode(Serial1.read());
  }
  if (gps.location.isUpdated()) {
    lat = gps.location.lat();
    lon = gps.location.lng();
  }
}

String checkGesture() {
  int f1 = analogRead(FLEX1);
  int f2 = analogRead(FLEX2);
  int f3 = analogRead(FLEX3);
  int f4 = analogRead(FLEX4);

  // Simple conditions (adjust thresholds as needed)
  if (f1 > 600 && f2 < 400 && f3 < 400 && f4 < 400) return "YES";
  if (f2 > 600 && f1 < 400 && f3 < 400 && f4 < 400) return "NO";
  if (f3 > 600 && f1 < 400 && f2 < 400 && f4 < 400) return "WATER";
  if (f4 > 600 && f1 < 400 && f2 < 400 && f3 < 400) return "HELP";

  return "";
}

// SETUP
void setup() {
  pinMode(SOS_PIN, INPUT_PULLUP);

  Serial.begin(9600);   // Debug
  Serial1.begin(9600);  // GPS
  Serial2.begin(9600);  // GSM

  lcd.init();
  lcd.backlight();
  lcd.print("Gesture Device");
  delay(2000);

  // Init GSM
  Serial2.println("AT");
  delay(1000);
  Serial2.println("AT+CMGF=1");  // SMS text mode
  delay(1000);
} 
void loop() {
  readGPS();

  // Check gestures
  String gesture = checkGesture();
  if (gesture != "") {
    lcd.clear();
    lcd.print("Gesture: ");
    lcd.print(gesture);
    Serial.println("Gesture: " + gesture);

    // If HELP gesture, send SMS
    if (gesture == "HELP") {
      String msg = "HELP! Location: ";
      msg += "https://maps.google.com/?q=";
      msg += String(lat, 6);
      msg += ",";
      msg += String(lon, 6);
      sendSMS(msg);
      lcd.clear();
      lcd.print("HELP SMS Sent!");
      delay(2000);
    }
    delay(1000);
  }

  // SOS Button
  if (digitalRead(SOS_PIN) == LOW) {
    lcd.clear();
    lcd.print("SOS Pressed!");
    String msg = "SOS! Location: ";
    msg += "https://maps.google.com/?q=";
    msg += String(lat, 6);
    msg += ",";
    msg += String(lon, 6);
    sendSMS(msg);
    delay(3000);
  }
}
int main(void) {
  init();         // Initialize Arduino core
  setup();        // Call setup once
  while (true) {  // Infinite loop
    loop();       // Keep running loop
  }
  return 0;       // Never reached
}

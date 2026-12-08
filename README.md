# MQTT-Communication-using-Arduino Wifi R4
## AIM:

To control an electrical device remotely through a cloud platform using MQTT communication and a Wi-Fi module.

## REQUIREMENTS:

Arduino UNO / ESP32 / ESP8266 Wi-Fi Module

USB Cable

PC/Laptop

Arduino IDE

Wi-Fi Network

Relay Module

LED / DC Load

Breadboard

Jumper Wires

Cloud Platform such as Blynk or ThingSpeak

MQTT Broker / MQTT Service

## DIAGRAM:

<img width="653" height="454" alt="image" src="https://github.com/user-attachments/assets/946f0b83-0d97-44c5-9ca7-68470e3f1a2c" />


## PROGRAM:
```

#define BLYNK_TEMPLATE_ID "TMPL3G6VfRBpc"
#define BLYNK_TEMPLATE_NAME "Ultra Sonic Sensor"
#define BLYNK_AUTH_TOKEN "RhQ77Nuz1lSRGpPvrKx86JLEsyzrn__4"

#include <WiFiS3.h>
#include <BlynkSimpleWifi.h>

char ssid[] = "Baranikumar's Galaxy S24+";
char pass[] = "baranikumar5116";

// HC-SR04
#define TRIG_PIN 9
#define ECHO_PIN 8

// Distance at which object is detected
#define DISTANCE_LIMIT 40

BlynkTimer timer;

// Switch state from Blynk
int ledSwitch = 0;

// --------------------------------------------------
// BLYNK SWITCH - V2
// --------------------------------------------------
BLYNK_WRITE(V2)
{
  ledSwitch = param.asInt();

  if (ledSwitch == 1)
  {
    digitalWrite(LED_BUILTIN, HIGH);
    Serial.println("Blynk Switch ON - LED ON");
  }
  else
  {
    digitalWrite(LED_BUILTIN, LOW);
    Serial.println("Blynk Switch OFF - LED OFF");
  }
}

// --------------------------------------------------
// ULTRASONIC SENSOR
// --------------------------------------------------
void checkDistance()
{
  // Trigger ultrasonic sensor
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  // Read echo
  long duration = pulseIn(ECHO_PIN, HIGH, 15000);

  // No echo
  if (duration == 0)
  {
    Serial.println("No Echo Received");

    Blynk.virtualWrite(V1, 0);
    Blynk.virtualWrite(V3, 0);

    return;
  }

  // Calculate distance in cm
  float distance_cm = (duration * 0.0343) / 2.0;

  // Display distance
  Serial.print("Distance = ");
  Serial.print(distance_cm, 1);
  Serial.println(" cm");

  // Send distance to Gauge V1
  Blynk.virtualWrite(V1, distance_cm);

  // ------------------------------------------------
  // OBJECT DETECTION
  // ------------------------------------------------

  if (distance_cm <= DISTANCE_LIMIT)
  {
    // Object is close
    Blynk.virtualWrite(V3, 1);

    Serial.println("Object Detected");

    // Automatic LED ON
    digitalWrite(LED_BUILTIN, HIGH);

    // Update Blynk switch
    Blynk.virtualWrite(V2, 1);

    ledSwitch = 1;
  }
  else
  {
    // No object close
    Blynk.virtualWrite(V3, 0);

    Serial.println("No Object Nearby");

    // LED OFF
    digitalWrite(LED_BUILTIN, LOW);

    // Update Blynk switch
    Blynk.virtualWrite(V2, 0);

    ledSwitch = 0;
  }
}

// --------------------------------------------------
// SETUP
// --------------------------------------------------
void setup()
{
  Serial.begin(115200);

  // HC-SR04
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // LED
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW);

  // Connect Blynk
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);

  // Check ultrasonic every 200 ms
  timer.setInterval(200L, checkDistance);
}

// --------------------------------------------------
// LOOP
// --------------------------------------------------
void loop()
{
  Blynk.run();
  timer.run();
}

```

## OUTPUT:

<img width="1101" height="657" alt="image" src="https://github.com/user-attachments/assets/c7cb1264-a932-4c04-8e8e-acbbd1a7b5cc" />

<img width="1103" height="656" alt="image" src="https://github.com/user-attachments/assets/63ad462b-c940-4ce8-b5ef-bed0ef2aaf09" />

<img width="1044" height="654" alt="image" src="https://github.com/user-attachments/assets/5ef70a93-a63a-4604-b5c3-b38b5c708a7f" />

<img width="1227" height="765" alt="image" src="https://github.com/user-attachments/assets/b6f2fae0-8dc3-4622-a9b5-a3d962f1014f" />

## RESULT:

The cloud-based device control system was successfully implemented using MQTT and Wi-Fi communication. The device was remotely controlled by sending ON/OFF commands through the MQTT communication channel. The experiment demonstrated the use of IoT cloud connectivity, MQTT messaging, Wi-Fi communication, and remote device control.

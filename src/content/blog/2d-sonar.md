---
title: I made a small 2D-SONAR setup
date: 2026-12-29
tag: electronics
excerpt: A 2D-SONAR System I made using ESP-32S, HC-SR04 Ultrasonic Sensor and an SG90 Servo Motor
---

<figure class="side">
  <img
      src = "/files/post004/setup.jpg"
      alt = "setup"
      loading="lazy"
  >
  <figcaption>
    The overall setup, motor is underneath the cardboard mount. And before you ask, the compass is just used as a weight for the box (no other reason, I swear)
  </figcaption>
</figure>

A few days ago I posted about my first experience with a micro-controller, and said that I would try to dabble around making some basic stuff to learn more. That's what I just did.

## How I got around to it:
I was desperately searching for small projects, messed around with a 16x2 LCD display and a matrix membrane keypad, but it wasn't enough to make me feel like I've learned something. Most of the projects I saw online were either too complex, required too much hardware, 3D printing, soldering or they were not of much use. Then I searched for what people make as their first few projects with microcontrollers and saw this. I thought this might just be the one I was looking for. It's simple, useful, and appropriately educational and fun to make.

## Hardware I used:
- ESP-32S dev module (refer to my log 3 for exact pinout)
- breadboard
- 2 resistors (2.2KΩ)
- a lot of jumper cables
- SG90 Servo motor
- HC-SR04 Ultrasonic sensor
- a 5V barrel-jack DC power adapter with a 4-pin (male) board (++--)
- a desktop/laptop computer
- a micro-USB cable for uploading firmware to and powering the ESP-32 (you might need a USB-C if you have a newer board)
  
## Details:

<figure class="side">
    <img
        src="/files/post004/divider.jpeg"
        alt="logic for voltage divider"
        loading="lazy"
    >
    <figcaption>
        Logic for voltage divider using the 2 resistors (2.2KΩ) (AI-generated)
    </figcaption>
</figure>

<table>
  <caption>Connections</caption>

  <thead>
    <tr>
      <th scope="col">From</th>
      <th scope="col">To</th>
      <th scope="col">Purpose</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>HC-SR04 VCC</td>
      <td>ESP32 VIN)</td>
      <td>Sensor power</td>
    </tr>
    <tr>
      <td>HC-SR04 GND</td>
      <td>ESP-32 GND</td>
      <td>Sensor ground</td>
    </tr>
    <tr>
      <td>HC-SR04 TRIG</td>
      <td>ESP32 GPIO5</td>
      <td>Trigger pulse</td>
    </tr>
    <tr>
      <td>HC-SR04 ECHO</td>
      <td>GPIO19 via divider (2.2 kΩ + 2.2 kΩ)</td>
      <td>Echo to ESP32</td>
    </tr>
    <tr>
      <td>SG90 Red</td>
      <td>5 V (adapter)</td>
      <td>Servo power</td>
    </tr>
    <tr>
      <td>SG90 Brown</td>
      <td>GND (common)</td>
      <td>Servo ground</td>
    </tr>
    <tr>
      <td>SG90 Yellow</td>
      <td>ESP32 GPIO18</td>
      <td>Servo control (PWM)</td>
    </tr>
    <tr>
      <td>ESP32 GND</td>
      <td>Adapter GND</td>
      <td>Common ground (on breadboard)</td>
    </tr>
    <tr>
      <td>ESP32 USB</td>
      <td>Laptop USB</td>
      <td>ESP32 power (and programming)</td>
    </tr>
  </tbody>
</table>

```cpp collapse=10 title="Sketch"
#include <Arduino.h>
#include <WiFi.h>
#include <WebServer.h>
#include <WebSocketsServer.h>
#include <ESP32Servo.h>

// ---------- WIFI ----------

const char* ssid = "*********"; // enter your ssid and password here
const char* password = "**********************";

// ---------- HARDWARE ----------

#define SERVO_PIN 18
#define TRIG_PIN 5
#define ECHO_PIN 19

Servo radarServo;

// ---------- RADAR CONFIGURATION ----------

const int MIN_ANGLE = 20;
const int MAX_ANGLE = 160;
const int STEP = 5;

const unsigned long SETTLE_TIME = 150;
const unsigned long ECHO_TIMEOUT = 25000;

int currentAngle = MIN_ANGLE;
int direction = 1;

unsigned long moveTime = 0;

bool waitingForServo = false;
bool scanning = true;

// ---------- SERVERS ----------

WebServer server(80);
WebSocketsServer webSocket(81);

// ---------- WEBPAGE ----------

const char webpage[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta name="viewport"
      content="width=device-width, initial-scale=1">

<title>ESP32 Ultrasonic Radar</title>

<style>
body {
  background: #07120d;
  color: #00ff88;
  font-family: Arial, sans-serif;
  text-align: center;
  margin: 0;
  padding: 15px;
}

h2 {
  margin-bottom: 10px;
}

canvas {
  background: #020905;
  border: 1px solid #00aa55;
  border-radius: 12px;
  width: 100%;
  max-width: 800px;
  height: auto;
}

.info {
  margin: 15px;
  font-size: 18px;
}

button {
  background: #00aa55;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 12px 22px;
  margin: 5px;
  cursor: pointer;
}

button:hover {
  background: #008844;
}

#status {
  font-size: 14px;
}
</style>
</head>

<body>

<h2>ESP32 ULTRASONIC SONAR</h2>

<canvas id="radar"
        width="800"
        height="450"></canvas>

<div class="info">
  Angle: <span id="angle">0</span>&deg;
  |
  Distance: <span id="distance">--</span> cm
</div>

<div>
  <button onclick="sendCommand('START')">Start</button>
  <button onclick="sendCommand('STOP')">Stop</button>
  <button onclick="clearRadar()">Clear</button>
</div>

<p id="status">Connecting...</p>

<script>

const canvas = document.getElementById("radar");
const ctx = canvas.getContext("2d");

const W = canvas.width;
const H = canvas.height;

const centerX = W / 2;
const centerY = H - 25;

const radius = 380;
const maxDistance = 200;

let currentAngle = 90;
let points = [];

let socket;

// ---------- WEBSOCKET ----------

function connectWebSocket() {

  socket = new WebSocket(
    "ws://" + window.location.hostname + ":81/"
  );

  socket.onopen = function() {
    document.getElementById("status").innerText =
      "Connected";
  };

  socket.onclose = function() {
    document.getElementById("status").innerText =
      "Disconnected. Reconnecting...";

    setTimeout(connectWebSocket, 2000);
  };

  socket.onmessage = function(event) {

    let data;

    try {
      data = JSON.parse(event.data);
    } catch (e) {
      return;
    }

    if (typeof data.angle !== "number") return;

    currentAngle = data.angle;

    document.getElementById("angle").innerText =
      data.angle;

    if (data.distance > 0) {

      document.getElementById("distance").innerText =
        data.distance.toFixed(1);

      points.push({
        angle: data.angle,
        distance: data.distance,
        time: Date.now()
      });

    } else {

      document.getElementById("distance").innerText =
        "No echo";
    }

    // Prevent unlimited memory growth
    if (points.length > 500) {
      points.shift();
    }
  };
}

function sendCommand(command) {

  if (socket && socket.readyState === WebSocket.OPEN) {
    socket.send(command);
  }
}

function clearRadar() {
  points = [];
}

// ---------- COORDINATES ----------

function toXY(angle, distance) {

  const rad = angle * Math.PI / 180;

  const scaled = distance / maxDistance * radius;

  return {
    x: centerX - scaled * Math.cos(rad),
    y: centerY - scaled * Math.sin(rad)
  };
}

// ---------- DRAW RADAR ----------

function drawRadar() {

  ctx.clearRect(0, 0, W, H);

  ctx.strokeStyle = "#006633";
  ctx.lineWidth = 1;

  // Distance rings
  for (let d = 50; d <= maxDistance; d += 50) {

    const r = d / maxDistance * radius;

    ctx.beginPath();
    ctx.arc(
      centerX,
      centerY,
      r,
      Math.PI,
      2 * Math.PI
    );
    ctx.stroke();

    ctx.fillStyle = "#00aa55";
    ctx.font = "13px Arial";
    ctx.fillText(
      d + " cm",
      centerX + 5,
      centerY - r
    );
  }

  // Angular guide lines
  for (let a = 0; a <= 180; a += 30) {

    const p = toXY(a, maxDistance);

    ctx.beginPath();
    ctx.moveTo(centerX, centerY);
    ctx.lineTo(p.x, p.y);
    ctx.stroke();
  }

  // Remove old points after 5 seconds
  const now = Date.now();

  points = points.filter(p =>
    now - p.time < 5000
  );

  // Draw detected obstacles
  for (const p of points) {

    if (p.distance > maxDistance) continue;

    const pos = toXY(p.angle, p.distance);

    ctx.beginPath();
    ctx.arc(pos.x, pos.y, 4, 0, 2 * Math.PI);

    ctx.fillStyle = "#ff9933";
    ctx.fill();
  }

  // Draw scanning line
  const end = toXY(currentAngle, maxDistance);

  ctx.strokeStyle = "#00ff88";
  ctx.lineWidth = 3;

  ctx.beginPath();
  ctx.moveTo(centerX, centerY);
  ctx.lineTo(end.x, end.y);
  ctx.stroke();

  // Sensor origin
  ctx.beginPath();
  ctx.arc(centerX, centerY, 6, 0, 2 * Math.PI);
  ctx.fillStyle = "#00ff88";
  ctx.fill();

  requestAnimationFrame(drawRadar);
}

connectWebSocket();
drawRadar();

</script>

</body>
</html>
)rawliteral";

// ---------- ULTRASONIC SENSOR ----------

float measureDistance() {

  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  unsigned long duration =
    pulseIn(ECHO_PIN, HIGH, ECHO_TIMEOUT);

  if (duration == 0) {
    return -1;
  }

  return duration * 0.0343 / 2.0;
}

// ---------- SEND MEASUREMENT ----------

void sendMeasurement(int angle, float distance) {

  String json = "{";

  json += "\"angle\":";
  json += angle;

  json += ",\"distance\":";
  json += String(distance, 1);

  json += "}";

  webSocket.broadcastTXT(json);

  Serial.println(json);
}

// ---------- WEBSOCKET EVENTS ----------

void webSocketEvent(
  uint8_t client,
  WStype_t type,
  uint8_t* payload,
  size_t length
) {

  if (type == WStype_TEXT) {

    String command;

    for (size_t i = 0; i < length; i++) {
      command += (char)payload[i];
    }

    if (command == "START") {
      scanning = true;
      waitingForServo = false;
    }

    if (command == "STOP") {
      scanning = false;
    }
  }
}

// ---------- RADAR SCANNING ----------

void updateRadar() {

  if (!scanning) return;

  if (!waitingForServo) {

    radarServo.write(currentAngle);

    moveTime = millis();

    waitingForServo = true;

    return;
  }

  if (millis() - moveTime < SETTLE_TIME) {
    return;
  }

  float distance = measureDistance();

  sendMeasurement(currentAngle, distance);

  currentAngle += direction * STEP;

  if (currentAngle >= MAX_ANGLE) {
    currentAngle = MAX_ANGLE;
    direction = -1;
  }

  if (currentAngle <= MIN_ANGLE) {
    currentAngle = MIN_ANGLE;
    direction = 1;
  }

  waitingForServo = false;
}

// ---------- SETUP ----------

void setup() {

  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  digitalWrite(TRIG_PIN, LOW);

  radarServo.setPeriodHertz(50);
  radarServo.attach(SERVO_PIN, 500, 2400);

  radarServo.write(90);

  delay(1000);

  // Connect to WiFi
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  unsigned long start = millis();

  while (
    WiFi.status() != WL_CONNECTED &&
    millis() - start < 15000
  ) {
    delay(500);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {

    Serial.println();
    Serial.println("WiFi connected!");

    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());

  } else {

    Serial.println();
    Serial.println("WiFi connection failed.");
  }

  // HTTP webpage
  server.on("/", []() {
    server.send_P(200, "text/html", webpage);
  });

  server.begin();

  // WebSocket server
  webSocket.begin();
  webSocket.onEvent(webSocketEvent);

  Serial.println("Radar server started!");
}

// ---------- LOOP ----------

void loop() {

  server.handleClient();

  webSocket.loop();

  updateRadar();

  delay(2);
}
```

The ESP-32 connects to our WiFi network and creates a web-server (using Websockets) reachable by any laptop or mobile phone through its IP address while being connected to the same network. It rotates the motor from 20° to 160° in steps of 5° with enough delay for the sensor to measure the distances. It then sends the JSON object containing both the current angle and the measured distance to the client and the rendering of the visuals also happens on the client-side.

## My experience making this:
The initial part was fun. As soon as I got the motor and sensor I looked up the connections and started wiring. The biggest problem was that the motor uses 4.8V-6V DC and the sensor uses 5V DC supply so I couldn't power everything through the board itself so I had to use the adapter. 

First I tested the motor alone with the adapter and noticed the voltage was exceeding 5.6V (around 5.8V without load even though its labelled output is 5V) which was fine for the motor since it falls right into its 4.8-6 range but worried me about powering the sensor through the same adapter because it's only rated for 5V so exceeding it could cause problems. I am new to this so I didn't want to take unnecessary risks, so instead, I powered it through the board itself through the VIN pin which was giving around 4.6V (a bit lower, but less is safer than more). Eventually I tested both individually and there were no problems with their function. Since the GPIO pins are limited to 3.3V I used a voltage divider using the 2 resistors to reduce the voltage of the ECHO signal coming from the 5V sensor (even though it was operating at around 4.6V).

Then the biggest hurdle was mounting the sensor on the motor. I didn't purchase any ready-made mounts. As you can see in the picture I ended up taping it to a cardboard (funnily enough, from the same box it was shipped in) but that was a decision I came to after a lot of back and forths. ( I literally removed and re-taped cardboard 4-5 times because I couldn't decide if that was the best solution).

 First I tried using the cardboard but the wires were making it difficult for the motor to rotate freely, and the cardboard itself was not very sturdy, so I removed and tried mounting it directly using pinholes in the motor horn but the jumper cable connections below the horn were getting loose and would disconnect after a few seconds of operation so that was not the ideal scenario. I was also worried it would rotate full 360° because of the length of the rigid cable coverings which would interfere when they collide with the motor body, but turns out the motor can't rotate more than 180° anyway like most servo motors (except when modified). So I went back to the cardboard plan and though it wasn't the most elegant solution, I had to make do with what I could manage. It was spinning fine (a few wires were still getting in the way, so I used a rubber-band to bundle them), though it was also rotating in the wrong way due to my cardboard tilting (going from looking straight to looking a bit upwards), but that was a compromise I was willing to make.


Then I just used AI to help me get the sketch for the firmware because I was more interested in the hardware side rather than wasting my time making an HTML page and styling for the visualisation. It worked as expected after that, thankfully. 

<figure>
    <img
        src="/files/post004/visual_output.jpg"
        alt="visualisation of the SONAR readings"
        loading="lazy"
    >
    <figcaption>
        How clients see the readings visualised through the web-server
    </figcaption>
</figure>

The experience taught me some useful things which I'll remember (this log will help with that).

**Regards,**  
**Harshit Lakhotia**
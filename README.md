# roborush_25

// Define this to print BLYNK info to Serial Monitor
#define BLYNK_PRINT Serial

// Include necessary libraries
#include <WiFi.h>
#include <WebServer.h>
#include <BlynkSimpleEsp32.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* pass = "YOUR_WIFI_PASSWORD";

#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_DEVICE_NAME "YOUR_DEVICE_NAME"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

// Initializing Web Server on port 80
WebServer server(80);

// Defining hardware pins
const int SENSOR_PIN = 34;
const int RED_PIN = 25;
const int GREEN_PIN = 26;
const int BLUE_PIN = 27;
const int BUZZER_PIN = 13;

// Defining the sensor value range
const int SENSOR_MIN = 400;
const int SENSOR_MAX = 3000;

// Global variables
int percentage = 0;
String status = "GOOD";
bool isPoorAirNotified = false; // Flag to prevent notification spam

const char* htmlPage = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
    <title>ESP32 Air Quality Monitor</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root { --aqi-color: #00ff8c; --progress: 0; }
        body { font-family: 'Poppins', sans-serif; background: linear-gradient(-45deg, #0f2027, #203a43, #2c5364); background-size: 400% 400%; animation: gradientBG 15s ease infinite; color: #e0e0e0; text-align: center; margin: 0; padding: 20px; display: flex; justify-content: center; align-items: center; height: 100vh; box-sizing: border-box; }
        @keyframes gradientBG { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }
        h1 { font-weight: 700; color: #ffffff; position: absolute; top: 20px; width: 100%;}
        .card { background: rgba(255, 255, 255, 0.1); backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px); border-radius: 20px; padding: 25px; width: 300px; box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37); border: 2px solid var(--aqi-color); transition: transform 0.3s ease, border-color 0.5s ease; }
        .card:hover { transform: translateY(-10px); }
        .card h2 { margin-top: 0; font-weight: 400; font-size: 1.2em; display: flex; align-items: center; justify-content: center; gap: 10px; color: #f0f0f0; }
        .icon { width: 24px; height: 24px; }
        .data { font-size: 2.8em; font-weight: 700; color: #ffffff; }
        .unit { font-size: 0.8em; color: #b0b0b0; }
        .sub-data { font-size: 1.1em; color: #d0d0d0; margin-top: 10px; }
        .aqi-gauge { position: relative; width: 150px; height: 150px; margin: 10px auto; }
        .gauge-bg { fill: none; stroke: rgba(0,0,0,0.3); stroke-width: 15; }
        .gauge-progress { fill: none; stroke: var(--aqi-color); stroke-width: 15; stroke-dasharray: 440; stroke-dashoffset: calc(440 - (440 * var(--progress)) / 100); transform: rotate(-90deg); transform-origin: 50% 50%; transition: stroke-dashoffset 0.5s ease, stroke 0.5s ease; stroke-linecap: round; }
        .gauge-text { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }
    </style>
</head>
<body>
    <h1>ESP32 Air Quality Monitor</h1>
    <div class="card" id="aqi_card">
        <h2><svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path><path d="M12 12c-3 0-6 1.343-6 3s3 3 6 3 6-1.343 6-3-3-3-6-3z"></path><path d="M12 2v2.146a10.02 10.02 0 013.91 1.09l1.458-1.458a2.502 2.502 0 013.535 3.535l-1.458 1.458A10.02 10.02 0 0122 12"></path></svg>Air Quality</h2>
        <div class="aqi-gauge">
            <svg width="150" height="150" viewBox="0 0 150 150"><circle class="gauge-bg" cx="75" cy="75" r="70"></circle><circle class="gauge-progress" cx="75" cy="75" r="70"></circle></svg>
            <div class="gauge-text data"><span id="aqi_percent">--</span><span class="unit">%</span></div>
        </div>
        <p class="sub-data" id="aqi_status">--</p>
    </div>
<script>
    const root = document.documentElement;
    function updateData() {
        fetch('/data')
            .then(response => response.json())
            .then(data => {
                document.getElementById('aqi_percent').innerText = data.percentage;
                document.getElementById('aqi_status').innerText = data.status;
                root.style.setProperty('--progress', data.percentage);
                if (data.status === 'GOOD') { root.style.setProperty('--aqi-color', '#00ff8c'); }
                else if (data.status === 'MODERATE') { root.style.setProperty('--aqi-color', '#ffb700'); }
                else { root.style.setProperty('--aqi-color', '#ff3d3d'); }
            })
            .catch(error => console.error('Error fetching data:', error));
    }
    updateData();
    setInterval(updateData, 3000);
</script>
</body>
</html>
)rawliteral";


// CORRECTED for Common Anode LED
void setLedColor(int red, int green, int blue) {
  // Logic is INVERTED. LOW turns the LED ON, HIGH turns it OFF.
  digitalWrite(RED_PIN, red > 0 ? LOW : HIGH);
  digitalWrite(GREEN_PIN, green > 0 ? LOW : HIGH);
  digitalWrite(BLUE_PIN, blue > 0 ? LOW : HIGH);
}

void readAndProcessSensors() 
{
    int sensorValue = analogRead(SENSOR_PIN);
    percentage = constrain(map(sensorValue, SENSOR_MIN, SENSOR_MAX, 0, 100), 0, 100);
    
    if (percentage > 75) 
    {
      status = "POOR";
      setLedColor(255, 0, 0); // Red
      digitalWrite(BUZZER_PIN, HIGH);
      
      // --- BLYNK ADDITION: Send notification if not already sent ---
      if (!isPoorAirNotified) {
        Blynk.logEvent("air_quality_alert", "Alert: Air quality is POOR!");
        isPoorAirNotified = true;
      }
      
    } else if (percentage > 35) 
    {
      status = "MODERATE";
      setLedColor(255, 255, 0); // Yellow
      digitalWrite(BUZZER_PIN, LOW);
      isPoorAirNotified = false; // Reset flag
      
    } else 
    {
      status = "GOOD";
      setLedColor(0, 255, 0); // Green
      digitalWrite(BUZZER_PIN, LOW);
      isPoorAirNotified = false; // Reset flag
    }
}

void handleRoot() {
    server.send(200, "text/html", htmlPage);
}

void handleData() {
    readAndProcessSensors(); // Read sensor just before sending data
    
    String json = "{";
    json += "\"percentage\":" + String(percentage) + ",";
    json += "\"status\":\"" + status + "\"";
    json += "}";

    server.send(200, "application/json", json);
}

void setup() {
    Serial.begin(9600);
    
    pinMode(RED_PIN, OUTPUT);
    pinMode(GREEN_PIN, OUTPUT);
    pinMode(BLUE_PIN, OUTPUT);
    pinMode(BUZZER_PIN, OUTPUT);
    
    // --- BLYNK ADDITION: Connect to Blynk ---
    Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
    
    // --- WEB SERVER SETUP (No changes) ---
    WiFi.begin(ssid, pass);
    Serial.println("Connecting to WiFi...");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("\nWiFi connected!");
    Serial.print("IP Address: http://");
    Serial.println(WiFi.localIP());
    server.on("/", handleRoot);
    server.on("/data", handleData);
    server.begin();
    Serial.println("Web server started!");
}

void loop() {
    server.handleClient(); // Handles requests for the local web server
    Blynk.run();           // Handles connection to the Blynk cloud
}

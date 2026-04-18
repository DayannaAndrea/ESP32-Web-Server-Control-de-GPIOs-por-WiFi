# ESP32-Web-Server-Control-de-GPIOs-por-WiFi
Servidor web embebido en un ESP32 que permite encender y apagar salidas digitales desde cualquier navegador conectado a la misma red WiFi.

---

## Código completo

```cpp
#include <WiFi.h>

const char* ssid     = ":D";
const char* password = "20032003";

WiFiServer server(80);

String header;
String output26State = "off";
String output27State = "off";

const int output26 = 26;
const int output27 = 27;

unsigned long currentTime  = millis();
unsigned long previousTime = 0;
const long timeoutTime     = 2000;

void setup() {
  Serial.begin(115200);
  pinMode(output26, OUTPUT);
  pinMode(output27, OUTPUT);
  digitalWrite(output26, LOW);
  digitalWrite(output27, LOW);

  Serial.print("Conectando a ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi conectado. IP:");
  Serial.println(WiFi.localIP());
  server.begin();
}

void loop() {
  WiFiClient client = server.available();

  if (client) {
    currentTime  = millis();
    previousTime = currentTime;
    String currentLine = "";

    while (client.connected() && currentTime - previousTime <= timeoutTime) {
      currentTime = millis();
      if (client.available()) {
        char c = client.read();
        header += c;

        if (c == '\n') {
          if (currentLine.length() == 0) {

            client.println("HTTP/1.1 200 OK");
            client.println("Content-type:text/html");
            client.println("Connection: close");
            client.println();

            // ── Rutas ─────────────────────────────────────────────
            if (header.indexOf("GET /26/on") >= 0) {
              output26State = "on";
              digitalWrite(output26, HIGH);
            } else if (header.indexOf("GET /26/off") >= 0) {
              output26State = "off";
              digitalWrite(output26, LOW);
            } else if (header.indexOf("GET /27/on") >= 0) {
              output27State = "on";
              digitalWrite(output27, HIGH);
            } else if (header.indexOf("GET /27/off") >= 0) {
              output27State = "off";
              digitalWrite(output27, LOW);
            } else if (header.indexOf("GET /all/on") >= 0) {
              output26State = "on";  digitalWrite(output26, HIGH);
              output27State = "on";  digitalWrite(output27, HIGH);
            } else if (header.indexOf("GET /all/off") >= 0) {
              output26State = "off"; digitalWrite(output26, LOW);
              output27State = "off"; digitalWrite(output27, LOW);
            }

            // ── Variables dinámicas ────────────────────────────────
            String cls26  = (output26State == "on") ? "on" : "off";
            String cls27  = (output27State == "on") ? "on" : "off";
            String lbl26  = (output26State == "on") ? "&#9679; encendido" : "&#9679; apagado";
            String lbl27  = (output27State == "on") ? "&#9679; encendido" : "&#9679; apagado";
            String href26 = (output26State == "on") ? "/26/off" : "/26/on";
            String href27 = (output27State == "on") ? "/27/off" : "/27/on";
            String btn26  = (output26State == "on") ? "APAGAR"  : "ENCENDER";
            String btn27  = (output27State == "on") ? "APAGAR"  : "ENCENDER";
            String bc26   = (output26State == "on") ? "btn-on"  : "btn-off";
            String bc27   = (output27State == "on") ? "btn-on"  : "btn-off";

            // ── HTML ───────────────────────────────────────────────
            client.println("<!DOCTYPE html><html lang='es'><head>");
            client.println("<meta charset='UTF-8'>");
            client.println("<meta name='viewport' content='width=device-width,initial-scale=1'>");
            client.println("<title>ESP32 Web Server</title>");
            client.println("<style>");
            client.println("*{margin:0;padding:0;box-sizing:border-box;}");
            client.println("body{background:#1a1a1a;font-family:sans-serif;min-height:100vh;display:flex;align-items:center;justify-content:center;}");
            client.println(".wrap{width:360px;padding:2rem 1.5rem;background:#222;border-radius:14px;border:1px solid #333;}");
            client.println("h1{color:#e8e8e8;font-size:1.2rem;font-weight:500;text-align:center;margin-bottom:.25rem;}");
            client.println(".sub{color:#555;font-size:11px;text-align:center;font-family:monospace;margin-bottom:1.5rem;}");
            client.println(".cards{display:grid;grid-template-columns:1fr 1fr;gap:12px;}");
            client.println(".card{background:#2a2a2a;border-radius:10px;padding:1.1rem;border:1px solid #333;text-align:center;transition:border-color .3s;}");
            client.println(".card.on{border-color:#3B6D11;}");
            client.println(".led{width:34px;height:34px;border-radius:50%;margin:0 auto 10px;background:#333;border:2px solid #444;transition:background .35s,border-color .35s;position:relative;}");
            client.println(".led.on{background:#639922;border-color:#97C459;}");
            client.println(".led.on::after{content:'';position:absolute;inset:-6px;border-radius:50%;border:2px solid rgba(151,196,89,.35);animation:ring 1.4s ease-out infinite;}");
            client.println("@keyframes ring{0%{transform:scale(1);opacity:1}100%{transform:scale(1.6);opacity:0}}");
            client.println(".gpio{font-size:10px;color:#555;font-family:monospace;margin-bottom:3px;}");
            client.println(".name{font-size:14px;font-weight:500;color:#d0d0d0;margin-bottom:8px;}");
            client.println(".state{font-size:11px;font-family:monospace;margin-bottom:12px;}");
            client.println(".state.on{color:#97C459;}.state.off{color:#555;}");
            client.println(".btn{display:block;width:100%;padding:9px;border-radius:6px;border:none;font-size:12px;font-weight:600;cursor:pointer;letter-spacing:.05em;text-decoration:none;transition:opacity .2s;}");
            client.println(".btn-on{background:#3B6D11;color:#C0DD97;}.btn-on:hover{opacity:.85;}");
            client.println(".btn-off{background:#2e2e2e;color:#888;border:1px solid #3a3a3a;}.btn-off:hover{background:#383838;}");
            client.println(".all-row{display:flex;gap:8px;margin-top:12px;}");
            client.println(".btn-all{flex:1;padding:9px;border-radius:6px;border:1px solid #333;font-size:12px;font-weight:600;cursor:pointer;background:#252525;color:#aaa;text-align:center;text-decoration:none;display:block;}");
            client.println(".btn-all:hover{background:#333;}");
            client.println("</style></head><body><div class='wrap'>");

            client.println("<h1>ESP32 Web Server</h1>");
            client.println("<p class='sub'>Control de salidas digitales</p>");
            client.println("<div class='cards'>");

            // Tarjeta GPIO 26
            client.println("<div class='card " + cls26 + "'>");
            client.println("<div class='led " + cls26 + "'></div>");
            client.println("<div class='gpio'>GPIO 26</div>");
            client.println("<div class='name'>Salida A</div>");
            client.println("<div class='state " + cls26 + "'>" + lbl26 + "</div>");
            client.println("<a href='" + href26 + "' class='btn " + bc26 + "'>" + btn26 + "</a>");
            client.println("</div>");

            // Tarjeta GPIO 27
            client.println("<div class='card " + cls27 + "'>");
            client.println("<div class='led " + cls27 + "'></div>");
            client.println("<div class='gpio'>GPIO 27</div>");
            client.println("<div class='name'>Salida B</div>");
            client.println("<div class='state " + cls27 + "'>" + lbl27 + "</div>");
            client.println("<a href='" + href27 + "' class='btn " + bc27 + "'>" + btn27 + "</a>");
            client.println("</div>");

            client.println("</div>"); // .cards

            // Botones globales — enlaces simples, sin JavaScript
            client.println("<div class='all-row'>");
            client.println("<a href='/all/off' class='btn-all'>Apagar todo</a>");
            client.println("<a href='/all/on'  class='btn-all'>Encender todo</a>");
            client.println("</div>");

            client.println("</div></body></html>");
            client.println();
            break;

          } else {
            currentLine = "";
          }
        } else if (c != '\r') {
          currentLine += c;
        }
      }
    }

    header = "";
    client.stop();
    Serial.println("Cliente desconectado.");
  }
}
```

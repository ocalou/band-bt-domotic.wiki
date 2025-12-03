## Nodos con hardware real
### Nodo Calidad de Aire
TBD

### Nodo Temperatura y Humedad
TBD

### Nodo Luminosidad Ambiente

Modelo del diseño de Fritzing del nodo TEMT 6000 Ambient Light Sensor:

<img width="554" height="281" alt="p1" src="https://github.com/user-attachments/assets/568ea063-abc3-4733-8b16-259258ec7887" />

Esquemático:

<img width="349" height="257" alt="p2" src="https://github.com/user-attachments/assets/20a50e6b-2971-4d20-b428-144aef22d91d" />

PCB:

<img width="394" height="285" alt="p3" src="https://github.com/user-attachments/assets/fafb9dbb-5069-4ffb-ae13-593c6690c057" />

Construcción real en tabla de prototipado:

![p6](https://github.com/user-attachments/assets/748ef813-0098-49a6-9d65-6e691c337aff)

Código que permite la comunicación de las lecturas del sensor de luz ambiente por MQTT:

```c
#include <PubSubClient.h>
#include <WiFi.h>

const char* ssid = "NAP_AP";      // Substituír polo SSID da nosa rede WiFi
const char* password = "NAPIOT_AP";  // Substituír polo password da nosa rede WiFi
const char* mqttServer = "test.mosquitto.org";
const int mqttPort = 1883;
const char* mqttUser = "";
const char* mqttPassword = "";

WiFiClient espClient;
PubSubClient client(espClient);

const int sensorPin = 3;  // Pin do sensor
const int ledPin = 14;    // Pin do LED
const int threshold = 200; // Threshold

void setup() {
    Serial.begin(115200);
    WiFi.begin(ssid, password);
    Serial.println("...................................");
    Serial.print("Conectando á WiFi.");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("Connectado á rede WiFi!");
    client.setServer(mqttServer, mqttPort);
    while (!client.connected()) {
        Serial.println("Conectando ao broker MQTT...");
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser
        // “único”!!
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword))
            Serial.println("Conectado ao broker MQTT!");
        else {
            Serial.print("Erro ao conectar co broker: ");
            Serial.print(client.state());
            delay(2000);
        }
    }
    pinMode(ledPin, OUTPUT);  // Poñémo-lo pin do LED en OUTPUT

}
void loop() {
    client.loop();
      
    int sensorValue = analogRead(sensorPin);  // Lemo-lo valor

    char str[16];
    sprintf(str, "%u", sensorValue);  // Con esto simulamos a xeración do valor dun sensor
    client.publish("SDGC-NAPIoT/luminosity2", str);  // Usar o mesmo topic que en Node-RED
    Serial.println(str);

    // Condición
    if (sensorValue > threshold) {
        digitalWrite(ledPin, LOW);  // Apagar LED
    } else {
        digitalWrite(ledPin, HIGH);   // Acender LED
    }

    delay(5000);
}
```

Consola del monitor serie donde se muestra la lectura de la luminosidad ambiente cada 5s.

<img width="519" height="729" alt="image" src="https://github.com/user-attachments/assets/0c30c4bd-f0fa-4da7-91df-64f955f4948f" />

Respuesta del LED físico:

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/1fcd78f0-63a7-4a05-b035-ff8e39db96f5" />

El topic al que se mandan los datos es `SDGC-NAPIoT/luminosity2`. Este es el topic al que se suscribe el nodo MQTT IN de Node-Red. En la siguiente captura se muestra la disposición de los nodos en Node-RED:

<img width="881" height="270" alt="image" src="https://github.com/user-attachments/assets/08bad963-73e4-415d-a3d7-6f541b3b0c42" />

El actuador se simula con un switch. Cuando la lectura sobrepasa un umbral, el switch debe apagarse. Para esto utilizamos el nodo FUNCTION con la siguiente lógica:

<img width="867" height="748" alt="image" src="https://github.com/user-attachments/assets/0a59ca6d-50db-42f8-b8a8-d85df50014fc" />

En las siguientes capturas se muestra el chart del Dashboard 2.0. El switch se mantiene apagado hasta que la lectura sobrepasa el umbral, cambiando su estado de forma automática.

<img width="929" height="822" alt="image" src="https://github.com/user-attachments/assets/887f5fc8-f5c8-4a21-aec8-c58caee400a8" />
<img width="935" height="819" alt="image" src="https://github.com/user-attachments/assets/2cae797b-fc73-4959-8866-888585df62f3" />


### Nodo Humedad de Suelo
TBD
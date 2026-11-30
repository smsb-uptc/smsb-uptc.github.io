# Monitor SMSB

Panel web en tiempo real del **SMSB · Secador Solar de Briquetas** (Microcontroladores, UPTC).

- Arduino UNO: sensores DHT11, BH1750, DS3231, FZ0430 y ACS712.
- ESP32: recibe la trama del UNO por UART y la publica por **MQTT** en ThingSpeak.
- Este panel lee el canal público de ThingSpeak **3603880** y se actualiza cada 15 s.

Ver en línea: https://smsb-uptc.github.io/

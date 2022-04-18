
1. In this project, We use Google Cloud services like Cloud IOT Core, Pub/Sub, Google Cloud Run to track the live temperature using an ESP32 Microcontroller and BME680 temperature sensor.
2. We use Arduino, VS Code (as code editor) with Platform IO extension to manage ESP32 & BME680 devices.
3. We use Golang metric converter services to get messages from Pub/Sub service and post it to Prometheus.
4. Prometheus acts as an input data source to Grafana.
5. We use Grafana dashboard as user end interface.
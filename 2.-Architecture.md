<img width="614" alt="image" src="https://user-images.githubusercontent.com/98516168/163740196-a15b7b53-b6c2-4083-8a60-12be0f02009a.png">


1. ESP32 module receives data from BME680 sensor which reads the temperature around it (or in the room). We program this using VS Code (using Arduino framework). 
2. We use MQTT protocol to connect ESP32 to Cloud IOT Core.
3. Once successfully connected to Cloud IOT Core, we publish the received data to Pub/Sub service.
4. Then we need to create a service account with GCP, to create cloud run services.
5. After setting up Cloud run, we build and deploy Golang Metric converter, Prometheus and Grafana Containers to Cloud run.
6. GoLang container receives data from Pub/Sub service and sends it to Prometheus.
7. Grafana receives the data from Prometheus and posts it on Grafana dashboard which acts as a user end interface.

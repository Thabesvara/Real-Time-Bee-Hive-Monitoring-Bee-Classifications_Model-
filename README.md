Smart Beehive Monitoring and Classification System
1. Project Overview
The Smart Beehive Monitoring and Classification System is an IoT- and AI-based solution designed to monitor beehive health, track bee activity, and identify different bee types using computer vision. The system integrates environmental sensors, motion detection, image processing, and a custom-trained YOLOv5 model to provide real-time monitoring through a Flask-based web dashboard.

The system aims to assist beekeepers in understanding hive conditions, monitoring bee activity, and observing changes in hive health through continuous data collection and automated classification.
2. Project Objectives
- Monitor internal and external beehive environmental conditions.
- Track hive weight variations to observe changes in honey storage and colony activity.
- Monitor buzzing intensity to study bee activity and potential stress conditions.
- Estimate bee entry and exit counts using infrared sensors.
- Capture bee images automatically based on motion detection.
- Classify Worker, Queen, and Drone bees using a custom-trained YOLOv5 model.
- Display real-time sensor readings, captured images, and classification results through a web-based dashboard.
3. System Architecture and Implementation
3.1 ESP32-Based Sensor Monitoring
The ESP32 microcontroller collects environmental and activity-related data from multiple sensors installed around the beehive.
Component	Function
DS18B20	Measures internal hive temperature.
DHT22	Measures external temperature and humidity.
Load Cell + HX711	Monitors hive weight variations.
MAX4466	Captures buzzing intensity for activity monitoring.
IR Sensors (2)	Estimates bee entry and exit counts.

The collected sensor readings are transmitted wirelessly to a Flask server running on a laptop through Wi-Fi communication.
3.2 ESP32-CAM and PIR-Based Image Acquisition
An ESP32-CAM module is integrated with a PIR motion sensor to automate image acquisition at the beehive entrance.
- The PIR sensor detects movement near the hive entrance.
- Upon motion detection, the ESP32-CAM captures an image.
- The captured image is transmitted to the Flask server over Wi-Fi.
- Images are stored in a dedicated directory for further processing and classification.
This approach enables automated image collection without requiring continuous manual monitoring.
3.3 AI-Based Bee Classification Using YOLOv5
A custom-trained YOLOv5 object detection model is integrated into the Flask application to identify and classify different types of bees.

Classification categories:
- Worker Bee
- Queen Bee
- Drone Bee
Detection and processing workflow:
1. The Flask server receives images from the ESP32-CAM.
2. OpenCV processes the uploaded images.
3. The trained YOLOv5 model performs object detection and classification.
4. Bounding boxes and class labels are generated for detected bees.
5. The system calculates the detected bee counts for each category.
6. Processed images and classification results are displayed on the web dashboard.
3.4 Flask-Based Web Application
A Python Flask application serves as the central processing and monitoring platform, integrating sensor communication, image acquisition, AI inference, and data visualization.

Key functionalities:
- Receives real-time sensor data from the ESP32.
- Handles image uploads from the ESP32-CAM.
- Performs YOLOv5-based bee detection and classification.
- Stores captured images and processed detection results.
- Provides a web interface for monitoring hive conditions.
Dashboard Features:
Feature	Description
Live Sensor Dashboard	Displays temperature, humidity, weight, and sound readings.
Bee Activity Monitoring	Displays bee counts obtained through IR sensors.
Image Monitoring	Shows the latest captured image.
Image Gallery	Maintains a collection of captured images.
AI Classification	Displays detected bee types, bounding boxes, and counts.
Data Visualization	Presents sensor readings and historical trends through graphs.

4. Communication and Data Flow
The system operates through two primary data acquisition pipelines.

Pipeline 1: Sensor Data Monitoring

ESP32 Sensors → ESP32 Microcontroller → Wi-Fi Communication → Flask Server → Web Dashboard

Pipeline 2: Image Acquisition and AI Classification

PIR Motion Detection → ESP32-CAM Image Capture → Wi-Fi Image Transmission → Flask Server → YOLOv5 Inference → Classification Results → Web Dashboard

Both pipelines operate together to provide an integrated monitoring solution.
5. Hardware Components
S.No.	Hardware Component	Quantity
1	ESP32 Development Board	1
2	ESP32-CAM Module	1
3	DHT22 Temperature and Humidity Sensor	1
4	DS18B20 Temperature Sensor	1
5	Load Cell with HX711 Module	1
6	MAX4466 Microphone Sensor	1
7	Infrared Sensors	2
8	PIR Motion Sensor	1
9	Lithium-Ion Battery (3.7V)	1

6. Software and Technologies
Technology	Application
Arduino IDE	ESP32 and ESP32-CAM firmware development.
Python	Backend development and AI integration.
Flask	Web server and application development.
YOLOv5	Bee detection and classification.
PyTorch	Deep learning model execution.
OpenCV	Image processing and visualization.
HTML and CSS	Web dashboard development.

7. Future Scope
- Cloud Integration: Enable remote hive monitoring and centralized data storage.
- Advanced Audio Analysis: Implement machine learning techniques to identify bee activity patterns and potential colony stress through sound analysis.
- Mobile Application: Develop a mobile dashboard for accessing hive information remotely.
- Solar-Powered Operation: Integrate solar energy harvesting for sustainable field deployment.
- Predictive Monitoring: Explore AI-based analysis of environmental and activity data to identify potential hive health issues.
8. Team Members and Contributions
Team Member	Responsibilities
Thabesvara A	YOLOv5 model training, bee detection and classification, Flask server integration, and web application development.
Kumaravel M J	Sensor data acquisition, ESP32 programming, and sensor integration.
Mukunth Kumar	Hardware assembly, component integration, and system testing.
Santha Kumar	Overall system design, implementation support, and project coordination.

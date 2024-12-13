# Scaled-Down Precision Farming Robot

## **Introduction**

### **Problem Statement**

Efficient weed management is one of the most pressing challenges in modern precision farming, significantly influencing crop yields and sustainability. Current methods often rely on manual labor or excessive herbicide use, which can be labor-intensive, costly, and environmentally damaging. Our project seeks to address these issues by developing an automated solution capable of identifying and targeting weeds with precision and efficiency.

### **Scope**

This project focuses on designing and building a scaled-down prototype of a precision farming robot that employs basic image processing techniques. The robot will operate in a controlled environment to detect and target simulated weeds, represented by simple patterns such as dots or marks. This foundational work serves as a stepping stone toward developing more advanced systems for real-world agricultural applications.

### **Significance**

By automating weed detection and targeting, this project reduces the need for intensive manual labor and excessive herbicide application, thereby enhancing the efficiency of weed management practices. It supports the broader goal of sustainable agriculture by conserving resources and minimizing environmental impacts. Furthermore, this project establishes a platform for future innovations in precision farming technologies, contributing to the advancement of eco-friendly and resource-efficient agricultural systems.

---

## **Objectives**

- [ ] Develop a scalable precision farming robot prototype.  
- [ ] Implement basic image processing techniques for weed detection.  
- [ ] Integrate motor controls for navigation and targeting.  
- [ ] Test the prototype in controlled environments.

---

## **Methodology**

### **Approach**

#### **Main Processing Unit**

The central processing is managed by a computer that runs an MQTT host and other necessary scripts. It acts as the control hub for data processing and communication.

#### **Use Basic Detection**

To simplify the development, simple dots or marks are used to represent weeds in initial testing. This modular design allows for future replacement with more sophisticated machine learning algorithms without disrupting the overall system.

#### **Basic Navigation**

Navigation is implemented using straightforward motor control methods, avoiding the complexity of GPS systems in this prototype phase.

---

### **Tools and Technologies Used**

- OpenCV for image processing.  
- Qt Framework for Desktop Application  
- Flutter for mobile application  
- Mosquitto as MQTT Broker  
- ESP32 microcontroller for controlling movements and targeting mechanisms.  
- Stepper or DC motors for navigation and servo motors for precise targeting.  
- Chassis built from aluminum for structural support.

---

### **Algorithms/Methods**

#### **Image Processing**

Basic thresholding techniques are applied to process images and identify target dots or marks representing weeds.

#### **Firmware Development**

The firmware of the See-and-Spray robot is specifically designed to manage the robot's hardware and communication systems efficiently. It includes dedicated code to control motor drivers, which regulate the robot's movement, and servo motors, ensuring precise actuation for targeted spraying. The firmware also integrates the MQTT protocol, enabling streamlined and efficient data transfer between the robot and external monitoring or control systems.

#### **Communication Protocol**

The MQTT protocol is used for data exchange between components, using two topics:

- **Video Topic**: Video data is converted to UTF-8 format before transmission.  
- **Control Topic**: Control data is sent and received in JSON format for streamlined communication.

**Chosen Implementation:** Mosquitto is used as the MQTT service in this project due to its reliability and open-source nature.

---

## **Implementation**

### **System Architecture**

The system architecture of this project is divided into two main components: the Rover and the Header. These components are designed to function independently, allowing for parallel development and seamless integration at a later stage. This modular approach enhances flexibility and ensures that each part can be optimized separately.

![Block Diagram](diagram-export-12-14-2024-2_19_45-AM.png)

---

### **Circuit Diagram**

![Circuit Diagram](circuit.png)

---

### **Rover**

The Rover forms the base of the system, utilizing a remote-controlled car powered by an ESP32 microcontroller to manage movement and actions. It employs stepper or DC motors for precise navigation, providing the foundation for mobility and adaptability. The Rover is responsible for carrying and supporting the Header, ensuring stability during operations.

### **Header**

The Header is a specialized mount that houses a servo motor, camera, and laser pointer. The camera facilitates image processing to identify targets, while the laser ensures precise alignment for targeting. This assembly is securely attached to the Rover but designed to allow necessary movement and adjustments, enhancing the system's versatility and effectiveness.

---

### **Key Components**

- Smart Phone as mounted camera.  
- ESP32 microcontroller  
- DC Motors with L298N motor Driver  
- Chassis made with Aluminium and Wood

---

### **Laser Positioning Logic**

#### **Input Parameters**

- **x:** X-coordinate of the detected location in the camera's frame.
- **Camera Width:** Total width of the camera frame in pixels.
- **Total Distance:** Horizontal range covered by the Camera on the ground.
- **Height of Servo Motor:** Distance between the servo and the ground.

### **1. Mapped X Distance**

```
X_mapped = (x / Camera Width) * Total Distance
```

### **2. Offset from Center**

```
X_offset = Total Distance / 2 - X_mapped
```

### **3. Servo Angle (θ)**

```
θ = 90 - arctan(X_offset / Height of Servo Motor)
```


![Servo Diagram](servo.png)

---

## **Applications**

- The **PyQt6 desktop application** is responsible for sending control commands to the robot over MQTT, offering functionalities like manual control and task scheduling.
- The **Flutter mobile application** facilitates video streaming by handling data from the camera and transmitting it over MQTT.

---

## **Challenges**

- Ensuring accurate detection with basic algorithms.  
- Achieving smooth integration of hardware components.  
- Managing real-time communication and data processing with MQTT.

---

## **Results and Discussion**

### **Results**

**Navigation and Targeting:** The Rover moved accurately in response to control commands, and the servo motor adjusted the laser pointer's angle based on the detected target's position. This allowed the laser to align with the detected weed position for simulated targeting.

**Real-Time Communication:** The MQTT protocol facilitated seamless data transmission between the desktop application, mobile app, and the Rover. Video feeds were streamed reliably, and control commands were received without noticeable latency.

**System Integration:** The desktop and mobile applications provided an intuitive interface for controlling the robot and monitoring its operations. The system was successfully tested under controlled conditions, confirming that it met the initial objectives for prototype performance.

### **Limitations**

The prototype is currently limited to controlled environments, basic detection techniques, and manual calibration of system parameters. It lacks autonomous navigation, advanced weed recognition algorithms, and integration with field-ready technologies. These limitations stem from the project's focus on developing a foundational prototype within resource constraints.

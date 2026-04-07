# 🚀 Anomaly Detection in Rural-to-Urban Transportation & Ride-Sharing System

### *(CNN–BiLSTM Based Driver Behavior Analysis + Smart Ride Booking Platform)*

---

## 🌟 Overview

This project is a **comprehensive smart transportation platform** that combines:

* 🧠 **AI-based driver behavior monitoring**
* 🚗 **Ride-sharing & booking system**
* 📦 **Logistics optimization between rural and urban areas**

It enables:

* **Drivers** to publish rides with available vehicle capacity
* **Customers** to book rides or transport goods
* **Admins** to monitor driver safety using deep learning

The system improves **efficiency, safety, and accessibility** in transportation networks by integrating **machine learning + full-stack development + real-time interaction**.

---

## 🎯 Key Features

### 👤 Customer Module

* 🔍 Search available rides (source → destination)
* 📅 Book rides based on availability
* 📦 Book goods transport (based on vehicle capacity)
* 📊 View booking history & status

### 🚗 Driver Module

* ➕ Post new rides with:

  * Source & destination
  * Date & time
  * Available vehicle capacity (passengers/goods)
* ✏️ Manage and update rides
* 📥 View incoming booking requests
* ✅ Accept / reject bookings

### 🧠 AI-Based Monitoring Module

* 📡 Analyze GPS trajectory data
* ⚠️ Detect unsafe driving behavior
* 📊 Generate anomaly scores using CNN–BiLSTM
* 🚨 Flag high-risk drivers

### 🛠️ Admin Module

* 👥 Manage users (drivers & customers)
* 📊 Monitor driver risk levels
* 📍 View trajectory insights
* 🚨 Take action on flagged drivers

---

## 🧠 System Architecture

```
                         +--------------------------+
                         |   Customer Interface     |
                         | (Search & Book Rides)    |
                         +------------+-------------+
                                      |
                                      v
                         +--------------------------+
                         |   Backend API Layer      |
                         | (Node.js / Express)      |
                         +------+--------+----------+
                                |        |
                +---------------+        +----------------+
                |                                        |
                v                                        v
     +------------------------+              +------------------------+
     | Ride Management Module |              | Booking Management     |
     | - Post Ride            |              | - Request Booking      |
     | - Capacity Handling    |              | - Accept / Reject      |
     +-----------+------------+              +-----------+------------+
                 |                                           |
                 v                                           v
        +---------------------+                   +---------------------+
        |   Database Layer    |                   |  User Management    |
        | (Users, Rides,      |                   | (Drivers/Customers) |
        |  Bookings)          |                   +---------------------+
        +----------+----------+
                   |
                   v
        +----------------------------+
        | GPS Data Processing Layer  |
        | - Upload Trajectories      |
        | - Data Cleaning            |
        +-------------+--------------+
                      |
                      v
        +-----------------------------+
        | CNN + BiLSTM Model          |
        | - Feature Extraction (CNN)  |
        | - Sequence Learning (BiLSTM)|
        +-------------+---------------+
                      |
                      v
        +-----------------------------+
        | Anomaly Detection Engine    |
        | - Score Calculation         |
        | - Threshold Alerts          |
        +-------------+---------------+
                      |
                      v
        +-----------------------------+
        | Admin Dashboard             |
        | - Risk Monitoring           |
        | - Alerts & Insights         |
        +-----------------------------+
```

---

## 🏗️ Tech Stack

### 💻 Frontend

* React.js (Admin Dashboard)
* HTML, CSS, JavaScript

### ⚙️ Backend

* Node.js + Express
* REST APIs for ride booking & management

### 🧠 Machine Learning

* Python
* TensorFlow / Keras
* CNN + BiLSTM Hybrid Model

### 🗄️ Database

* MongoDB (Users, Rides, Bookings)

### 📊 Data Processing

* GPS Trajectory Data (.plt files)
* Scikit-learn (Normalization & Scaling)

### ☁️ Tools & Deployment

* Render (deployment)
* GitHub (version control)

---

## 📂 Project Structure

```
Final-Year-Project-main/
│
├── logistics-admin/        # Admin Dashboard (React)
├── backend/                # Node.js APIs
│   ├── routes/
│   ├── models/
│   └── controllers/
│
├── simulator/              # GPS Data Simulation
│   └── gps_simulator.py
│
├── uploads/                # GPS trajectory data
├── Trajectory/             # Raw datasets
├── scaler/                 # Pre-trained scalers
├── render.yaml             # Deployment config
└── README.md
```

---

## ⚙️ Installation & Setup

### 🔧 Backend Setup

```bash
cd backend
npm install
npm start
```

### 🌐 Frontend Setup

```bash
cd logistics-admin
npm install
npm start
```

### 🧠 ML Module Setup

```bash
pip install -r requirements.txt
python gps_simulator.py
```

---

## 📈 AI Model Details

* **CNN Layer** → Extract spatial driving features
* **BiLSTM Layer** → Learn sequential movement patterns
* **Output** → Anomaly score representing driving behavior

## 🔄 Workflow

### 🚗 Driver Flow

1. Register/Login
2. Post ride with capacity
3. Receive booking requests
4. Accept/Reject customers

### 👤 Customer Flow

1. Register/Login
2. Search rides
3. Book ride / goods transport
4. Track booking status

### 🛠️ Admin Flow

1. Monitor system
2. Analyze driver behavior
3. Identify risky drivers
4. Take action

---

## 🧪 Use Cases

* 🚚 Rural-to-Urban Goods Transport
* 🚗 Ride Sharing & Carpooling
* 🛣️ Smart Traffic Monitoring
* 🚨 Driver Safety Analytics
* 📦 Logistics Optimization

---

## 🔮 Future Enhancements

* 📍 Real-time ride tracking (Maps API)
* 💳 Payment gateway integration
* 📱 Mobile application (Android/iOS)
* 🤖 Transformer-based anomaly detection
* ☁️ Cloud scaling with AWS

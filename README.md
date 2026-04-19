# Induced Current & Motion Data Logger

An efficient data acquisition system built with **Rust** designed for physics experiments. This tool synchronizes real-time data from an **Arduino** (measuring induced current) and a **smartphone** (via Phyphox for acceleration), providing filtered output for both local storage and real-time visualization.

## 🚀 Key Features

* **Multi-source Synchronization**: Utilizes `tokio` asynchronous runtime to handle Serial Port data and HTTP API requests simultaneously.
* **Real-time Signal Processing**: Includes a built-in low-pass filter (Alpha-threshold algorithm) to reduce noise from sensors.
* **High-Performance Output**:
    * **CSV Logging**: Automatically generates timestamped files (e.g., `data_19142205.csv`) for post-experiment analysis.
    * **UDP Broadcasting**: Streams data as JSON to port `5005`, enabling real-time plotting in MATLAB or other tools.
* **Stability**: Optimized for high-frequency concurrency, ensuring minimal data loss compared to traditional Python scripts.

## 🛠 Usage Instructions

### 1. Arduino Setup
* Connect your Arduino board to your computer via USB.
* Upload the induced current measurement sketch (e.g., using INA219).
* Ensure the final results are outputted via `Serial.println()` so the Rust program can capture the serial stream.

### 2. Phyphox Setup (Smartphone)
* Open the **Phyphox App** on your phone and select the **Acceleration** experiment.
* Enable **"Allow remote access"** from the top-right menu.
* Ensure both your computer and smartphone are connected to the **same local network (Wi-Fi)**.
* Update the `PHONE_IP` constant in `main.rs` with the IP address shown in the app.

### 3. Real-time Plotting
* The system broadcasts data via UDP (Default port: `5005`).
* You can use a plotting script (e.g., in **MATLAB**) to receive the UDP packets for live visualization of the relationship between motion and induced current.

## 📋 Technical Stack

* **Language**: Rust
* **Async Runtime**: `tokio`
* **Communication**: `serialport`, `reqwest` (HTTP), `tokio::net::UdpSocket`
* **Serialization**: `serde_json`, `csv`, `chrono`

## ⚙️ Quick Start

1.  **Configure Constants**:
    Modify the following in `main.rs`:
    ```rust
    const MATLAB_IP: &'static str = "127.0.0.1:5005";
    const PHONE_IP: &'static str = "192.168.1.xxx"; // Your Phone's IP
    const PORT_NAME: &'static str = "COM3";           // Your Arduino Port
    ```

2.  **Run the Program**:
    ```bash
    cargo run --release
    ```

## 📊 Data Structure

The exported JSON and CSV fields include:
* `timestamp`: Elapsed time since the start of the experiment (ms).
* `acc_x/y/z`: Filtered acceleration data from the phone.
* `current_raw`: Original raw current data from Arduino.
* `current_fil`: Filtered current data for smoother analysis.
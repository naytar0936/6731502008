# Gravity Meter Dashboard Implementation Plan

## Goal Description
Create a simple web dashboard using HTML/CSS/JavaScript that displays a "Gravity Meter".
- **Visuals**: An icon (e.g., a leaf or water drop) that moves vertically based on soil moisture levels.
    - **Dry Soil**: Icon falls (high gravity).
    - **Wet Soil**: Icon floats up (low gravity).
- **Control**: A "Water" button that, when clicked, sends a command to an ESP32 to turn on a Pump/LED and updates the visual state to "float" the icon back up.
- **Hardware Integration**: The system will design a communication protocol (e.g., MQTT over WebSockets) for real-time interaction between the web dashboard and the ESP32.

## User Review Required
> [!IMPORTANT]
> **Communication Protocol**: I recommend using **MQTT over WebSockets** (e.g., HiveMQ public broker or similar) for "instant" real-time communication between the web page and ESP32. Alternative is HTTP polling, which is slower.
> **Icons**: I will use a simple CSS shape or emoji for the icon to avoid image assets dependencies for now.
> **ESP32**: This plan covers the *web dashboard* implementation and provides the *logic description* for the ESP32.

## Proposed Changes

### Frontend (Web Dashboard)
I will create a single HTML file with embedded CSS and JS for simplicity.

#### [NEW] [index.html](file:///c:/Newweb%20Tarta/New%20folder%20(2)/index.html)
- **Structure**:
    - Header: "Gravity Meter".
    - Visualization Area: A vertical container representing the soil/gravity field.
    - Icon: A div/element absolutely positioned within the container.
    - Controls: A "Water" button.
- **Styling (`<style>`)**:
    - Container with a gradient background (brown for soil to blue for sky/water?).
    - Smooth CSS transitions for the icon movement (`top` or `transform`).
    - Modern, clean UI.
- **Logic (`<script>`)**:
    - **MQTT Client**: Use `paho-mqtt` or similar library via CDN to connect to a broker.
    - **State Management**:
        - Listen to moisture topic (e.g., `garden/gravity/moisture`).
        - Map moisture (0-100) to vertical position (Bottom-Top).
        - Handle "Water" click: Publish message `ON` to `garden/gravity/pump` and locally animate the icon floating up (simulate re-hydration).
    - **Simulation Mode**: If no hardware is connected, a "Simulate Drying" loop will decrease moisture over time to demonstrate the "falling" effect.

### ESP32 Logic (Reference)
*This logic will be implemented in C++/Arduino on the device.*
- **Connect** to WiFi and MQTT Broker.
- **Subscribe** to `garden/gravity/pump`.
- **Loop**:
    - Read Soil Moisture Sensor.
    - Publish value to `garden/gravity/moisture`.
    - If message `ON` received on pump topic:
        - Turn on GPIO (Pump/LED).
        - Wait X seconds.
        - Turn off.

## Verification Plan

### Automated Tests
- None for this simple HTML/JS project.

### Manual Verification
1.  **Open `index.html`** in a browser.
2.  **Verify UI**: Check if the dashboard renders with the gravity meter and button.
3.  **Test Animation**:
    - Click "Water". Confirm the icon floats up.
    - Observe the icon "falling" slowly (simulated drying) if enabled.
4.  **Test MQTT (Optional)**:
    - Use a separate MQTT client (e.g., MQTT Explorer) to publish "low moisture" and see if the icon drops.
    - Click "Water" and see if the dashboard publishes the command.

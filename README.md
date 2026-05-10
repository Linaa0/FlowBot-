# FlowBot

FlowBot is a smart, solar‑powered water‑pumping and monitoring system designed to automate water flow, track real‑time sensor data, and provide full remote control through a modern web dashboard.

## Features

- Smart pump control (start/stop)
- Real‑time monitoring of:
  - Flow rate
  - Water pressure
  - Control box temperature
- Automatic safety logic to protect the pump
- Solar‑powered hardware system
- Web dashboard built with modern frontend tools
- User authentication and pump registration
- Alerts for abnormal pressure or temperature
- Clean UI with light/dark mode

## Tech Stack

### Hardware
- Solar panel power system
- Pump + valves + relay control
- Temperature, pressure, and flow sensors
- Microcontroller for data collection and control logic

### Software
- Frontend: Vite + React + Tailwind CSS
- Backend: Node.js + Express
- Database: MongoDB or PostgreSQL
- API for sensor data, pump control, and user management

## Project Structure

```
FlowBot/
├── frontend/        # React + Vite dashboard
├── backend/         # Node.js + Express API
├── hardware/        # Sensor logic + wiring diagrams
└── README.md
```

## How It Works

1. Sensors collect real‑time data from the pump system  
2. The microcontroller sends data to the backend API  
3. The dashboard displays live values and controls  
4. Safety logic automatically adjusts pump behavior  
5. Solar power keeps the system running off‑grid  

## Installation (Frontend)

```
cd frontend
npm install
npm run dev
```

## Installation (Backend)

```
cd backend
npm install
npm start
```

## Build for Production

```
npm run build
```

## License

This project is open‑source and available under the MIT License.

Welcome to the quantum-inverter-controller wiki!

# Quantum Inverter Controller Wiki

## Overview
The Quantum Inverter Controller is an open-source Python-based tool to remotely manage hybrid inverters like **Deye**, **Sinexcel**, and others.

It enables smart energy strategies like:
- Controlled discharge based on battery SOC
- Time-based logic for daily net metering or self-consumption
- Peak shaving and load balancing
- Forecast-driven operation (planned)

## Modules
- `main.py`: Runtime logic & scheduler
- `modbus_interface.py`: Inverter Modbus communication
- `strategy_engine.py`: Strategy logic
- `scheduler.py`: Hourly actions (basic version)
- `requirements.txt`: Python libraries

## Supported Inverters
- Deye LV and HV inverters
- Sinexcel PCS (100kW+)
- Others via config

## Requirements
- Python 3.8+
- Modbus TCP (RTU planned)
- Optional: Raspberry Pi or Linux server

## License
MIT — Free to use, modify and redistribute.

# Railway Train Management System (SIH Project)

## Project Overview
This project provides an intelligent railway train management system for section controllers and loco pilots, addressing the Smart India Hackathon problem statement for optimized track assignments and real-time train monitoring.

## Features
- MILP-based track assignment optimization
- Real-time train simulation and monitoring
- Mobile-friendly loco pilot interface
- Web-based controller dashboard
- GeoJSON-based railway mapping

## Setup Instructions
1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the Flask backend:
   ```bash
   python backend/app.py
   ```

3. Open frontend interfaces:
   - Loco Pilot: `frontend/loco_pilot/index.html`
   - Controller Dashboard: `frontend/controller_dashboard/index.html`

## Project Structure
- `backend/`: Server-side logic for simulation and optimization
- `data/`: Static train data and railway maps
- `frontend/`: Client-side interfaces
- `docs/`: SIH submission materials
- `tests/`: Basic validation tests

## SIH Alignment
This solution addresses real-time train management challenges with AI-powered optimization and user-friendly interfaces for both loco pilots and section controllers.
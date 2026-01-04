

# Smart Parking System — Hack4Delhi Entry

This repository contains the Smart Parking System project — an end-to-end solution combining IoT, computer vision, and web technologies to build an automated parking management platform. We're submitting this project to Hack4Delhi.

Team Hackers:
- Anumaan Whig
- Arnav Gupta
- Riya Mehdiratta
- Aryan Goel
- Bhavesh Bhardwaj

Hackathon: Hack4Delhi

Short description
-----------------
Smart Parking System automates vehicle detection and gate control, provides license-plate recognition, and offers a web dashboard for users and admins to manage bookings, view analytics, and receive alerts.

Why this is for Hack4Delhi
-------------------------
- Solves an urban mobility pain point (parking scarcity and management).
- Uses low-cost IoT (ESP32 + IR sensors) for edge detection and automation.
- Integrates computer vision for real-world automation (license plate recognition).
- Cloud-backed web dashboard for real-time monitoring and analytics.

Highlights / Key Features
-------------------------
- Automated gate control and real-time slot monitoring via ESP32 and IR sensors.
- License plate detection using OpenCV + OCR to assist automated access and logging.
- FastAPI backend with JWT-based authentication and REST APIs consumed by the frontend and ESP32 devices.
- React frontend with booking flow, admin dashboard, device management and alerts.
- Firebase (Firestore + Storage) for data persistence and media.

Repository structure (high level)
--------------------------------
- backend/        — FastAPI app, services, routers, models, and scheduler jobs
- frontend/       — React app (UI, pages, components)
- detection/      — CV scripts and detection pipeline
- iot/            — ESP32/Arduino sketches and firmware

Quick start (developer)
-----------------------
1. Clone this repository:

	 git clone <your-fork-or-this-repo-url>

2. Backend (server)

	 - Create a Python 3.10+ virtual environment and activate it.
	 - Install dependencies:

		 pip install -r backend/requirements.txt

	 - Configure Firebase credentials: place your Firebase admin JSON in `backend/` (example present in repo: `final-project-5c102-firebase-adminsdk-fbsvc-db3f030fd6.json`).

	 - Run the backend:

		 python backend/main.py

3. Frontend

	 - From `frontend/`, install npm packages and run the dev server (requires Node 16+):

		 cd frontend
		 npm install
		 npm run dev

4. ESP32 / IoT

	 - Flash the ESP32 code in `iot/` to your device, update Wi-Fi and backend API endpoint settings in the sketch, and power the board.

Notes
-----
- There are sample environment/config files in `backend/config/`.
- The repo includes demo images and references used in the original project.

How we tested (smoke tests)
---------------------------
- Local backend + frontend run to validate API and UI flows.
- ESP32 connected via hotspot to confirm sensor readings and API posts.
- Detection scripts run on sample images to validate OCR and plate detection.

Demo & Links
------------
- Original article & demos: (kept for reference) 
	- https://www.linkedin.com/pulse/how-i-built-smart-parking-system-esp32-fastapi-mm-salman-faris-owfgc/
	- https://medium.com/@mmsalmanfaris/how-i-built-a-smart-parking-system-with-esp32-and-fastapi-b2c1bcafcb2e

Contribution
------------
This repo is open for improvement. If you want to contribute:

1. Fork the repo.
2. Create a branch: git checkout -b feature/your-feature
3. Make changes and open a pull request explaining your changes.

Contact
-------
For questions and collaboration, reach out to the team members listed above.

License
-------
This project is provided for Hack4Delhi submission and demo purposes. Please contact the team for licensing or reuse.

Good luck to all Hack4Delhi teams — we look forward to the showcase!


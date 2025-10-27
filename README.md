Self-Driving Car Simulation
A realistic, browser-based 3D simulation of an autonomous vehicle navigating a multi-lane highway with dynamic traffic, traffic signals, and pedestrians. Built with Three.js, this project demonstrates advanced AI-driven behaviors like collision avoidance, lane changing, overtaking, and emergency braking in a visually engaging environment.
Failed to load imageView link

Description
This simulation places you in the driver's seat of a self-driving car (a red Tesla-like model) on a straight highway. The vehicle autonomously maintains speed, changes lanes to overtake slower traffic, stops at red lights, and reacts to pedestrians and erratic drivers. The environment includes:

A foggy, sky-blue highway with backdrop.
Dynamic traffic with "rash" drivers (20% of cars) who speed and weave aggressively.
Synchronized traffic signals and crosswalks.
Crossing pedestrians who dodge the approaching vehicle.

The simulation runs at ~60 FPS and scales smoothly. No manual controls are needed – watch the ACANS in action!
Features

Autonomous Navigation: The car accelerates to target speeds (up to ~22 mph scaled), brakes smoothly for signals and obstacles, and performs natural lane changes every 10-30 seconds.
Collision Avoidance: Detects front cars, pedestrians, and imminent threats; applies emergency braking or evasive maneuvers (e.g., swerve right then left).
Overtaking Logic: Prefers right-lane passing for slower vehicles ahead, but slows down if the path is blocked or at a red light.
Traffic Simulation: 10-15 AI cars with variable speeds (normal: 6-9 mph; rash: 9-15 mph), random lane changes, and signal obedience (rash drivers ignore more).
Traffic Signals & Crosswalks: 4+ groups with realistic cycles (30s green/red, 3s yellow); car stops 15 units early.
Pedestrian AI: 3+ walkers crossing lanes; they "dodge" by speeding up when the car approaches, triggering gentle braking.
Visual Realism: Textured asphalt road, white lane markings, lit 3D car models (body, cabin, wheels), ambient/directional lighting, and fog for depth.
Stats Overlay: Real-time display of speed, lane, steering angle, and velocities.
Responsive UI: Welcome screen, start/stop buttons, thank-you credits, and fullscreen canvas.

How to Run

Clone or Download: Save the ACANS_Simulation_Final.html file to your local machine.
Open in Browser: Double-click the file or open it in any modern web browser (Chrome, Firefox, Safari recommended).
Start the Simulation: Click "Start Simulation" on the welcome screen. The canvas will fade in, and the autonomous drive begins.
Interact:

Click "Stop Simulation" to pause and view credits.
Click "Restart Simulation" to reload.


Troubleshooting:

Ensure internet access for loading Three.js CDN and external textures (Unsplash for skyline, Polyhaven for asphalt).
If textures fail to load, the simulation falls back to solid colors.



No installation or build tools required – it's a single HTML file!
Technologies Used

Three.js (r128): Core 3D rendering engine for scene, camera, meshes, lighting, and textures.
HTML5 Canvas & WebGL: For high-performance graphics rendering.
JavaScript (ES6): Handles physics (velocity, acceleration, friction), AI logic, and event listeners.
External Assets:

Fonts: Google Fonts (Montserrat, Orbitron).
Textures: Unsplash (LA skyline), Polyhaven (asphalt road).


Libraries: None additional; pure vanilla JS for lightweight performance.

Physics & AI Details

Constants: Tuned for ~60 FPS (e.g., acceleration: 0.003/frame, friction: 0.0005/frame).
Behaviors:

Longitudinal: PID-like speed control with signal/collision overrides.
Lateral: Steering via atan2 for lane centering; lerp for smooth transitions.
Rash Drivers: 2x acceleration, 50% less braking/friction, sharper turns.


Scalability: Easily extend by adding more traffic/signal spawns or keyboard overrides.

Credits

Developers: Samarthya Rindani [F055] • Advay Pednekar [F051] • Aneesh Paranjape [F044]

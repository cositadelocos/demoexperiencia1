# demoexperiencia1
experiencia 
Probador de Ropa Ancestral AR - Implementation Plan
Goal Description
Build a web-mobile application for an Ancestral Clothing AR Virtual Try-On experience. The application provides a highly realistic material-based UI (Cotton, Wool, Lace) using CSS and WebGL textures. Following material selection, a Face/Pose scanning phase activates to track the user in real-time, displaying a vertical laser scan. Finally, digital textiles are mapped dynamically to the user's body joints using MediaPipe Pose and Three.js.

User Review Required
IMPORTANT

3D Assets: Do you have existing assets (images, PBR textures, glTF 3D models) for Algodón, Lana, and Encaje that you would like me to use?
Initial Approach: For the dynamic rigging implementation, I will map basic 3D cylindrical/flat meshes to the bones/joints and apply placeholder textures/colors until actual assets are provided. Do you agree with this placeholder strategy?
Tech Stack: I plan to use Vanilla JavaScript with Vite and Vanilla CSS with Three.js and MediaPipe. Is this acceptable?
Proposed Changes
Configuration and Setup
package.json
 & vite.config.js
Initialize project and dependencies (three, @mediapipe/tasks-vision).
index.html
Set up overall DOM structure for full-screen UI and AR view.
UI Layout and Shaders
src/style.css
Add highly polished CSS to create hyper-realistic UI interfaces.
src/ui.js
Logic to render the selection menu and sub-menus (Indígena/Afro) and handle transitions between UI states (Home -> Scanning -> AR Try-On).
AR & Computer Vision Core
src/main.js
 (Canvas 2D instead of Three.js)
Handles <video> element and webcam streams.
Integration of MediaPipe Face Landmarker to detect the face.
When face is detected: Draw a face filter (mask) and run a "Scanning/Randomizing" animation for ~3 seconds.
Integration of MediaPipe Pose Landmarker to extract the 33 body points.
Canvas 2D logic: After scanning, draw 2D polygons (Torso, Arms, Pelvis, Legs) mapped to the 2D screen coordinates of the Pose Landmarks. The polygons will scale and stretch to adapt to the body naturally.

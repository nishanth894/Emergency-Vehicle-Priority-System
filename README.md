# Emergency-Vehicle-Priority-System
Developed a smart traffic management system to detect emergency vehicles such as  ambulances and fire trucks. Implemented computer vision techniques to identify emergency vehicles using traffic  camera feeds.
Overview

AmbuRoute is a single-page web app that simulates emergency vehicle routing and traffic signal priority.
It renders a live map, computes a route from Source to Destination, animates vehicle movement, and “waves” green lights ahead to save time.
Controls support manual inputs and an AI voice Q&A flow to set source/destination via microphone.
Core Parts

Map and Tiles
Initializes a Leaflet map and switches between Road (OSM) and Satellite layers.
Reference: index.html
Vehicle Marker and Theme
Custom ambulance/fire truck marker with animated beacons; dynamic theme per vehicle type.
Reference: index.html
Voice Setup Route (AI Q&A)
Speaks prompts in order: Source State → Source District → Destination State → Destination District → Destination Hospital; then listens and fills the form.
Reference: voiceSetupRoute
Routing
Uses OSRM online routing; falls back to a straight-line polyline if OSRM fails.
References:
fetchOSRMRoute
buildRoute
Traffic Signals and Priority
Generates intersections along the route, colors them red/green, and toggles greens near the vehicle or when it passes.
References:
buildIntersectionsFromRoute
wavePriorityAround
setLight
Simulation Loop and Stats
Advances the vehicle along the polyline at selected speed; updates ETA, cleared intersections, and time saved.
References:
startSim
updateStats
Rendering Helpers
Refreshes map layers/markers and centers view on the route start.
Reference: refreshMap
Data Flow

Inputs:
Source: State, District
Destination: State, District, Hospital
Vehicle type, Emergency toggle, Map view, Signal count, Speed
Internal derivation:
pseudoCoord(state, districtOrHospital) creates lat/lng near the state centroid for predictable demos.
Route computed via OSRM or fallback.
Intersections sampled along route; nearestIndex cached for switching logic.
Outputs:
Vehicle movement, signal colors, stats panel (ETA, cleared, time saved), siren audio when emergency mode is on.
Voice Flow

Speak and Listen
Uses Web Speech API: speechSynthesis for prompts and SpeechRecognition for the user’s answers.
Shows a status line: Mic ready / Listening / Heard: “...” or “Voice not supported” to guide the user.
Matching
Fuzzy matching for state/district names; hospital selection recognizes Apollo, Fortis, Government, Civil.
Reference: speak/speakThen/initRecognition/listenOnce and matchers
Priority Logic

Strategy
When in emergency mode, signals within a radius or past the nearest route index switch to green.
As the vehicle passes beyond an intersection, lights revert to red after a small offset.
Effects
Each green adds to “cleared count” and “saved seconds” to quantify benefits.
Resilience

Tiles and Routing
Map tiles default to OSM; satellite uses ArcGIS. If OSRM is unreachable, a straight route is drawn.
Data
States list is static; districts use a small fallback per state. Hospitals are synthetic per district for demo reliability.
Running

Open the app: http://127.0.0.1:5508/
For voice:
Use Chrome, allow microphone access when prompted.
Click Voice Setup Route, then answer each prompt clearly.
Code Map

UI Controls and Layout: index.html
Map Initialization and Tiles: index.html
Vehicle and Themes: index.html
Voice Components: index.html
Data Population: populateStates/populateDistricts/populateHospitals
Routing/Intersections: index.html
Simulation: index.html

📘 Days 2–4 — Building a Functional Web Music Player (Iteration Phase)
🎯 Overview

Over the past three development sessions, I transitioned my project from a basic prototype into a functional browser-based music player with playlist support, playback controls, and interactive UI behavior.

These sessions focused heavily on debugging, refining state management, and understanding how JavaScript interacts with the DOM in real-time applications.

🧱 Day 2 — Core Playback + File System Integration
🧠 Focus

Establishing reliable audio playback and learning how browsers handle local files.

✅ Completed Work
Implemented file input system for selecting local audio files
Learned and used URL.createObjectURL() to safely load local media
Built basic audio playback using the HTML <audio> element
Added Play, Pause, and Stop controls
Introduced UI status updates for user feedback
🧠 Key Concepts Learned
Browser security restrictions around local file access
DOM event handling (change, click)
Basic state updates in UI (textContent updates)
Audio element control methods (play(), pause(), currentTime)
⚠️ Challenges
Debugging JavaScript syntax errors
Understanding why file loading required blob URLs instead of direct paths
🎧 Day 3 — Progress Bar + Interactive Playback Feedback
🧠 Focus

Adding real-time feedback to make the player feel like a real application.

✅ Completed Work
Built visual progress bar UI
Implemented timeupdate event listener for real-time tracking

Calculated playback percentage using:

currentTime / duration × 100
Enabled click-to-seek functionality (jumping to specific timestamps)
🧠 Key Concepts Learned
Real-time event loops in the browser
Ratio-to-percentage UI mapping
Bidirectional interaction (audio → UI and UI → audio)
DOM style manipulation using JavaScript
⚠️ Challenges
Handling NaN values when audio duration was not yet loaded
Understanding synchronization between audio state and UI state
🎵 Day 4 — Playlist System + Navigation Controls
🧠 Focus

Expanding from single-track playback to multi-track playlist functionality.

✅ Completed Work
Created dynamic playlist array structure
Implemented track loading system (loadTrack)
Built Next and Previous track navigation
Added playlist rendering in UI
Introduced active track selection logic
🧠 Key Concepts Learned
State management using variables (currentTrackIndex)
Array-based application structure
Event-driven navigation systems
Importance of single source of truth in application state
⚠️ Challenges
State inconsistencies due to multiple variables tracking the same value
Bugs caused by typos and mismatched object properties (url vs src)
Debugging event listeners not firing due to DOM timing issues
🧠 Key Insight From Days 2–4

The biggest learning outcome was not feature implementation—it was understanding that:

A working application depends more on consistent state management than on individual functions.

Once state was unified and logic was simplified, the system became stable.

🚀 Current Project Status

The music player now supports:

Local file loading
Playlist creation
Playback controls (play/pause/stop)
Next/previous navigation
Progress bar synchronization
Click-to-seek functionality
🛣️ Next Development Goals

Planned improvements moving forward:

Active playlist item highlighting (UI feedback)
Time display (current / total duration)
Keyboard controls (space, arrows)
Improved UI layout and styling
Drag-and-drop file support
Refactoring into cleaner modular structure
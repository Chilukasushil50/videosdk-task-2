# VideoSDK Coding Examples

This repository contains two standalone coding examples demonstrating different configuration features of the VideoSDK Prebuilt UI.

## Example 1: Audio-Only Room (`example1-audio-only.html`)
**Feature Showcased:** Hardware permission toggling for voice-only applications.
This script configures the SDK to act as an audio-only channel (similar to Discord voice channels or Clubhouse). It explicitly disables the webcam and screen-sharing functionalities, preventing the participant from enabling them while keeping the microphone active.

## Example 2: Restricted Webinar Viewer (`example2-webinar-viewer.html`)
**Feature Showcased:** Participant permission restrictions.
This script demonstrates how to configure the SDK for a webinar or livestream scenario. It joins the user to the meeting with their camera and microphone disabled, and explicitly removes their ability to toggle them on. The user is restricted strictly to viewing the stream and using the text chat.

## How to Run
1. Clone this repository.
2. Open either HTML file in your code editor.
3. Replace `"YOUR_API_KEY_HERE"` with your valid VideoSDK API key.
4. Run a local server (e.g., `npx live-server` or `python3 -m http.server 8000`) in the root directory.
5. Navigate to the respective HTML file in your browser to see the configured UI in action.
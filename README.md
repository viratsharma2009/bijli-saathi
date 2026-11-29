# Bijli Saathi – Voice Electricity Bill Assistant

A beginner-friendly, static web prototype for a voice-first electricity bill information assistant.

## Run locally
Open `index.html` in a modern browser. For microphone speech recognition, use Chrome on HTTPS or localhost and allow microphone permission. If voice recognition is unavailable, use the text input and sample question buttons.

## Run with Docker
Build: `docker build -t bijli-saathi .`
Run: `docker run --rm -p 8080:80 bijli-saathi`
Open: `http://localhost:8080`

## Demo data and limitations
This is a demonstration only. It is NOT connected to an electricity board, does not retrieve real bills, and does not make payments. The displayed ₹850 / 120 units / due date are sample values. Do not enter real consumer account details. Real integration would require an authorized utility API, secure authentication, privacy review, and payment-provider integration.

## GitHub
Create a PUBLIC repository named `bijli-saathi` and upload `index.html`, `Dockerfile`, and `README.md`. Do not upload passwords, API keys, or private user data.

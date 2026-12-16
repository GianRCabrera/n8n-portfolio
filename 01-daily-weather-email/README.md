# Daily Davao Weather Email

Sends me the current weather in Davao City every morning at 7 AM.

## How it works
1. **Schedule Trigger**: runs daily at 7:00 AM (Asia/Manila). A Manual Trigger is kept for testing.
2. **HTTP Request**: calls the free Open-Meteo API for Davao's current weather.
3. **Gmail**: sends an email with temperature, wind speed and time, using n8n expressions.

## Skills used
Triggers · REST API calls · JSON data · Expressions · Gmail credentials · Publishing

## Files
- `Daily Davao Weather Email.json`: import into n8n with ⋯ → Import JSON

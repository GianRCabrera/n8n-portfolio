# Contact Form to Google Sheets

A public contact form that saves every submission to Google Sheets and sends the sender a personalized confirmation email.

## How it works
1. **n8n Form Trigger**: a hosted form with Name, Email and Message (all required).
2. **Google Sheets**: appends each submission as a new row with a timestamp.
3. **Gmail**: emails the sender a confirmation that includes their name and a copy of their message.

## Skills used
Form trigger · Google Sheets (append) · Field mapping · Referencing earlier nodes with `$('Node Name')` · Fixed vs Expression mode · Publishing versions

## Files
- `Contact Form to Sheets.json`: import into n8n with ⋯ → Import JSON

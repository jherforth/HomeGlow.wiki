# HomeGlow How-To: Google App Setup for Calendar 2-Way Sync and Google Photos

This guide walks through setting up one Google Cloud OAuth app for both:
- Google Calendar 2-way sync (read and write events)
- Google Photos integration (Google Photos Picker)

It is written for the current HomeGlow implementation.

## 1. Prerequisites

- A running HomeGlow instance.
- Access to HomeGlow Admin Panel.
- Access to Google Cloud Console.
- A stable encryption key in HomeGlow server configuration.

HomeGlow stores OAuth secrets and tokens encrypted. Configure ENCRYPTION_KEY before saving Google credentials.

- If ENCRYPTION_KEY is missing/invalid, the Connections UI will warn and Google setup will fail.
- In local setups, HomeGlow can also auto-generate a key file at server/data/.encryption-key.

## 2. Create Google Cloud Project

1. Open Google Cloud Console.
2. Create a new project (or select an existing one dedicated to HomeGlow).
3. Open APIs and Services.

## 3. Enable Required Google APIs

Enable all three APIs in the same project:

1. Google Calendar API
2. Google Photos Library API
3. Google Photos Picker API

Without the Photos Picker API, Google Photos source ingestion will not work.

## 4. Configure OAuth Consent Screen

1. In APIs and Services, open OAuth consent screen.
2. Choose External or Internal as needed.
3. Fill app name, support email, and developer contact email.
4. Add scopes requested by HomeGlow.

HomeGlow requests these scopes during authorization:

- openid
- email
- profile
- https://www.googleapis.com/auth/calendar
- https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata
- https://www.googleapis.com/auth/photospicker.mediaitems.readonly

5. If your app is in Testing mode, add your Google account under Test users.

## 5. Create OAuth Client Credentials

1. Open APIs and Services -> Credentials.
2. Create Credentials -> OAuth client ID.
3. Application type: Web application.
4. Add Authorized redirect URI.

Important:
- Use the exact redirect URI shown in HomeGlow Admin -> Connections -> Google Account.
- The URI must end with /api/connections/google/callback.
- For production OAuth clients, Google requires https.

## 6. Enter Credentials in HomeGlow

1. In HomeGlow, open Admin Panel -> Connections.
2. In Google Account:
- Paste Client ID
- Paste Client Secret
- Confirm or override Redirect URI only if needed
3. Click Save Credentials.
4. Click Authorize with Google.
5. Complete Google sign-in and consent.

If successful, HomeGlow shows the connected account and scope details.

## 7. Set Up Calendar 2-Way Sync

1. Open the Calendar widget settings.
2. Add Calendar.
3. Set Calendar Type to Google.
4. Select one of your Google calendars from the dropdown.
5. Save.

What 2-way means in HomeGlow:
- HomeGlow syncs events from Google into its calendar cache.
- For Google calendar sources, you can create, edit, and delete events from HomeGlow, and changes are pushed to Google.

Quick verification:
- Add an event from HomeGlow day view.
- Confirm it appears in Google Calendar.
- Edit or delete it in HomeGlow and confirm the change in Google Calendar.

## Video Walk Through
https://youtu.be/Nk1-teG6_Hk
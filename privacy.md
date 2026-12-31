---
title: Tellura Privacy Policy
---

[Русский](privacy.ru) · [Deutsch](privacy.de) · [Polski](privacy.pl) · [Türkçe](privacy.tr) · [Українська](privacy.uk) · [Беларуская](privacy.be) · [Қазақша](privacy.kk) · [Azərbaycanca](privacy.az) · [ქართული](privacy.ka) · [Հայերեն](privacy.hy) · [עברית](privacy.he)

# Tellura Privacy Policy

Last updated: December 31, 2026

## Who we are

Tellura is an audio guide app for walking around a city. It is made by an independent developer based in Georgia, who is responsible for your data. If you have a question about your data, write to vlntn.nzrnko@gmail.com.

## What we collect

### Your account

The first time you open Tellura, the app creates a guest account for you. It is a random id, not tied to your name, email or phone number. We use it to keep your settings, saved places, ratings and listened places on our server. After you sign in, your saved places, ratings and listened places come back when you reinstall the app or sign in on a new phone; what you did as a guest on that phone is added to your account. If you bought the earlier one-time Tbilisi unlock, signing in with Google keeps the purchase on your account across reinstalls and phones; as a guest, "Restore purchase" with the same Google Play account brings the purchase back, and once a purchase belongs to a signed-in account, sign in with that account to use it on another phone. The full stories you open, the number of full stories you have left, the city you buy and the walks you bought earlier are kept on your Tellura account. If you are a guest and reinstall the app without signing in, you lose them. You cannot use the app without it.

### Signing in

If you choose to sign in with Google (on iPhone, Apple sign-in will be added later), Google shares your email address and name with us, and we link them to your account. If you choose to sign in with your email instead, we send a one-time sign-in code to that address and keep the address on your account; we use it only to sign you in. Signing in is optional: everything in the app works as a guest.

### Your settings and activity

We store what you do in the app that you would expect to find again: your interface and narration language, your interests, places you saved, places you listened to and how far, your ratings of places and walks. This is linked to your account.

### Feedback you send

If you send feedback from the app, we store your message, the topics you picked, the app version, the platform (Android or iPhone), the app language and how many walks you finished. It is linked to your account so we can tell repeat feedback apart. Sending feedback is optional.

### Location

Tellura asks for your location to show where you are on the map and which places are near you. This happens on your phone.

Your location leaves the phone in two cases:

- **A walking route**: to a place, through the stops of a walk or in the navigator. The app sends your current position and the points of the route to our server, which asks Mapbox for the walking route and returns it.
- **The guide**: when you ask it something. The app sends your start point, and the finish if you chose one, to our server, which picks the places around it. See "The guide" below for what goes further.

During a walk, when stories are set to start on their own, Tellura also uses your location while the screen is off, so that a story starts when you reach a stop. If you allow notifications, one is shown the whole time. This happens on your phone and stops when you leave the walk, finish it or turn this off on the walk card.

The app remembers on your phone which of our cities you were last in and when. It keeps the city only, not your position, and does not send it anywhere. If you turn on walk reminders, the app uses this to decide whether to remind you about a walk you looked at: it does so only if you were in that city in the last 36 hours. You can turn reminders off in the app settings or with the button in the reminder itself.

We do not store your position. Location is optional: if you do not allow it, the app still works, without the "you are here" dot and directions from where you stand.

If you use My Places, Tellura keeps your saved names, icons and coordinates on this device until you sign in. At sign-in, the app adds those places to your profile so you can open them on other devices. You can delete individual places in the app. Deleting the account also deletes its places from our server.

### The guide

The guide is optional and works after you sign in. You can speak to it or tap its answers; speech becomes text on your phone, as described in "Voice commands".

When you ask the guide, the app sends our server your words, your answers earlier in this conversation, the app language, the local time, your start point and finish, and the names, icons and coordinates of your places from My Places. The server adds your interests and the places of the city around you and asks **Google Gemini**, an AI model, for an answer. Google receives:

- your words and the conversation so far;
- your interests, the app language and the local time;
- the names and icons of your places from My Places, without their coordinates;
- the list of city places around you with their distance and direction from you. Your exact coordinates are not sent, but this list shows roughly where you are;
- the weather forecast.

Google does not receive your name, email or account id from us. Google does not use these requests to improve its products and keeps them for a limited time to detect abuse. Do not tell the guide, or put into the name of a place, anything you want to keep private.

To answer with the weather in mind, our server asks **WeatherAPI.com** for the forecast. It sends only a fixed point in central Tbilisi, without your device coordinates, and nothing about you.

We do not store the conversation. To keep the daily limit, we count requests by your account id and by a one-way hash of your IP address; these counters are deleted within a few days.

### Voice commands

Voice commands are optional. When you use one, your phone's own speech recognizer turns your speech into text. On Android this is usually a Google service, on iPhone it is Apple's. Your voice recording never reaches our server.

The app then sends the recognized text, the language and the recognizer's confidence to our server, which works out the command (for example "what next" or "something nearby") and sends it back. We do not store the text.

### Usage statistics

The app records what happens in it so we can see what works: for example, that the app was opened, a place was opened, a story was played and how much of it was heard, a walk was started or finished. Each event carries your account id, a random id for the current app session, the app version, the interface and narration language, and the country code from your phone's region setting (for example "GE"). The country code comes from your phone's settings, not from your location or IP address.

On the first launch after installing from Google Play, the app also reads the install link once and records the campaign tags in it, if there are any: the source (`utm_source`), the campaign (`utm_campaign`) and the city the link was made for. They tell us which link or video brought people to the app. Nothing else from the link is kept.

These events never contain your email, your name, your location, anything you said, or what you typed. Our server keeps events for today and the previous 90 full days in UTC. Once a day we summarize older events and delete the individual records. The summaries contain no account or session IDs.

We mark your account once we have counted your first launch so we do not count you as a new user again. While part of a session is still within the 90-day window, we temporarily record which actions in that session we have already counted. Deleting your account removes these markers and the remaining events. We keep the overall summaries.

### Crash reports

When the app crashes or hits an error, it sends a report to Sentry so we can fix it. A report contains the error, your phone model and system version, the app version, the app session id, the interface and narration language, and whether you use a guest or a signed in account. It does not contain your account id, email, name or location, and the app never sends screenshots or screen recordings.

### Purchases

Tellura sells one-time in-app purchases: a city purchase, which opens every full story of one city, and a pack of 12 full stories, which you open one at a time or a whole walk at once, in any city. The previous version of Tellura still offers one-walk and three-walk passes. Walks and cities bought earlier stay open. The places whose full story you opened, the number of full stories you have left, and the cities and walks you bought are kept on your Tellura account; if a purchase is refunded, what it opened is closed again. Google Play processes the payment, and we never see your card details. We receive and store the purchase token, order id, product and time of the purchase, and use them only to unlock the content on your account. With a purchase, the app also sends Google Play a one-way hash of your Tellura account id, so the purchase stays tied to that account. When a purchase is refunded or charged back, we keep a record of it, without any link to your account, to stop the purchase from being used again. This record holds the purchase token, the order id, the time of the refund and the refund codes Google reports, and it stays after you delete your account. Everything else in this section is deleted with your account.

### Map

To draw the map, the app downloads map images from Mapbox. Like any website, Mapbox sees your IP address and which part of the map you are looking at.

### On your phone only

Downloaded walks and audio, the topics you marked as not interesting, and some app settings are kept on your phone and are not sent anywhere.

## What we do not do

- We do not sell your data.
- We do not show ads and do not share your data with advertisers.
- We do not track you across other apps or websites.
- We do not record or store your voice.
- We do not store your live location. Usage statistics never contain location or saved place data.

All data between the app and our servers travels encrypted (HTTPS).

## Services we use

- **Supabase** stores your account and data and runs our server functions. [Privacy policy](https://supabase.com/privacy)
- **Resend** delivers the sign-in code email if you sign in with your email. [Privacy policy](https://resend.com/legal/privacy-policy)
- **Mapbox** provides map images and walking routes. [Privacy policy](https://www.mapbox.com/legal/privacy)
- **Google Gemini** answers the guide's requests. [Privacy policy](https://policies.google.com/privacy), [terms](https://ai.google.dev/gemini-api/terms)
- **WeatherAPI.com** provides the weather forecast for the guide. [Privacy policy](https://www.weatherapi.com/privacy.aspx)
- **Sentry** receives crash reports. [Privacy policy](https://sentry.io/privacy/)
- **Your phone's speech recognizer** (Google on most Android phones, Apple on iPhone) turns speech into text for voice commands. [Google privacy policy](https://policies.google.com/privacy), [Apple privacy policy](https://www.apple.com/legal/privacy/)
- **Google** signs you in if you choose Google sign-in, and shows the in-app rating prompt from Google Play. [Privacy policy](https://policies.google.com/privacy)

## Where your data is kept and sent

Our server (Supabase) and everything it stores are in the European Union, in Frankfurt, Germany.

Four services we use are in the USA, where personal data is protected less than in Georgia and the EU:

- **Sentry** receives crash reports.
- **Resend** sends the sign-in code email, if you sign in with your email.
- **Mapbox** draws the map and builds walking routes: it receives your position when you ask for a route, and sees your IP address when the map loads.
- **Google Gemini** answers the guide: it receives what is listed in "The guide", only when you ask the guide.

The weather service, WeatherAPI.com, is in the United Kingdom and receives no data about you.

The first screen of the app says this, and tapping **Continue** there after you choose a language is your consent to these transfers. The app cannot work without them, so to withdraw your consent, delete your account and the app. Google, which signs you in with Google and processes Google Play purchases, works under its own privacy policy.

## How long we keep data

We keep your account data until you delete the account. The retention period for events is described under Usage statistics. Crash reports are kept by Sentry for up to 90 days. The counters of the guide's daily limit are kept for a few days. The record of a refunded purchase is kept as long as it is needed to stop that purchase from being used again.

## Deleting your account

You can delete your account and all data linked to it in the app at any time. See [how to delete your account](delete-account).

## Your rights

You can ask what data we hold about you, ask us to correct or delete it. Deleting the account in the app removes it; for anything else, write to vlntn.nzrnko@gmail.com and we will answer within 30 days. You can also complain to the data protection authority of your country; in Georgia this is the State Audit Office.

If your data leaks in a way that may harm you, we will tell the authority and you within the time the law sets.

## Children

Tellura is made for adults, people 18 and older. We do not knowingly collect data from children. If we learn that an account belongs to a child, we delete it.

## Changes

If this policy changes, we will update this page and the date at the top.

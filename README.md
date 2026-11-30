# Sahayak: care, made simpler

A voice-first care assistant for Indian families. A parent asks in Hindi or Hinglish for a
medicine refill or a doctor appointment. The family sets the rules and approves every step
from a dashboard.

> **This is a working prototype.** Pharmacy, clinic, payment and emergency alerts are
> **simulated**. Nothing is ordered, booked, charged or sent to anyone.

## Run it

Requires Docker with Docker Compose. No other setup.

```bash
docker compose up
```

Then open **http://localhost:8080**.

To stop: press `Ctrl+C`, then `docker compose down`.
If port 8080 is busy, change `"8080:80"` in `docker-compose.yml` (for example `"3000:80"`).

## Environment variables and API keys

**None.** The app is a single static page with no backend and no third-party API calls.
There is no `.env` file to create.

## Try it (2-minute tour)

1. **Voice first, no sign-in:** on the landing page click **Try the Voice**. The voice companion opens right away.
2. **Speak:** tap the 3D orb (Chrome or Edge). Sahayak greets you, then listens again by itself after each question. The orb reacts to your pointer, to listening and to Sahayak's voice (turn off *Hands-free* to tap each time). Switch **हिन्दी / English** for the language you speak. Try:
   - `Beta, meri sugar ki dawai khatam ho gayi hai.` → confirm quantity → family approves
   - `Kal subah Dr. Sharma ke clinic mein time lagwa dena.` → appointment request
   - `Mujhe seene mein dard ho raha hai.` → emergency card: call 112
   - `Ek aadmi ne phone karke OTP maanga.` → scam alert
   - `Aaj kaun si dawai leni hai?` → declined as a medical question, offers a person
   - English works too: `I need to refill my sugar medicine`, `I can't breathe`, `Someone is asking for my OTP`
3. **Family dashboard (optional):** click *Get Started*. The Join Us screen has a *Log in* switch and a *Continue with Google (demo)* button. All of it is a demo login: any email and a password of 6+ characters works (for example `rohan@example.com` / `secret123`). Phone number and name are optional. *Care Share* shows the request waiting for approval.
4. **Ops console:** see appointment, callback and consultation requests that need a human.
5. **Footer → Schedule a free consultation:** opens a Get in Touch popup; submissions appear in the Ops console.

Voice input uses the browser's built-in speech recognition. It works on `localhost` in
Chrome/Edge and needs an internet connection (the browser's speech service). If the mic is blocked,
the page says so; typing (under *Can't speak right now? Type instead*) works in every browser.

## What is real and what is simulated

| Real in this prototype | Simulated |
|---|---|
| Intent engine (Hindi, Hinglish, English): emergency, scam, medical-advice, refill, appointment | Pharmacy ordering and delivery |
| Safety checks before any refill (consent, approved list, prescription validity, max quantity) | Clinic confirmation of appointments |
| Family approval workflow (approve, decline, expiry, spending limit) | Payments |
| Spoken confirmation ("haan" / "nahi") and quantity stepper | Alerting family in an emergency (the app says so and tells the user to call 112) |
| Audit-style activity log (event type and time only, no transcripts) | Real login (any email and 6+ character password works; the voice page needs no login) |
| Data kept in the browser (`localStorage`) | Server, database, notifications |

Safety rules built into the code: emergency and scam words are checked first; Sahayak never
gives medical advice or dosing; only medicines on the family's verified list can be requested;
conversations are not stored.

## Project structure

```
docker-compose.yml   starts the app (docker compose up)
Dockerfile           nginx serving the static site
site/index.html      the whole app (HTML, CSS, JS in one file)
```

## Limitations

- State lives in the browser, so clearing site data resets the demo (use *Reset demo data* in the account menu).
- Not a medical device and not a replacement for medical care. In an emergency, call 112.

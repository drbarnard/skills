# Third-party SDK disclosure library

For each commonly-used iOS / mobile / web SDK, this reference provides:
1. Who they are (legal entity and HQ)
2. What data they collect from your users
3. A ready-to-paste disclosure paragraph for your privacy policy
4. The link to their privacy policy
5. Their CCPA "sale/share" / GDPR processor status default
6. Their App Privacy Details data-type categorisation (where they have published one)

**Use only the SDKs the user actually has.** Inventing a third party in the policy is itself a privacy violation. When in doubt, ask.

For unfamiliar SDKs, follow the pattern: name + legal entity + jurisdiction + data shared + purpose + link.

---

## How to classify a third party

**Service provider / processor** — bound by contract to use the data only on your instructions, only for the purpose you specify, and to delete or return the data when the relationship ends. CCPA carve-out: disclosures to service providers are not "sales" or "shares." GDPR equivalent: data processor (Art. 28).

**Third party / independent controller / "tracking" partner** — free to use the data for their own purposes (ad-network monetisation, fraud-fighting product, cross-customer benchmarks). CCPA: any disclosure for cross-context behavioural advertising is "sharing"; any monetary-consideration disclosure is "sale." GDPR: independent controller.

**Apple/Google platform infrastructure** — Apple's APNs, Sign in with Apple, MapKit; Google's FCM, Maps. Disclose, but not as a "third party"; reference the platform's privacy policy.

### Default classifications by SDK category

When an app uses an SDK under its standard DPA without enabling advertising or cross-customer-monetization features, the default classification is usually predictable:

| Category | Default | Common exceptions that flip the classification |
|---|---|---|
| Product analytics | Service provider | Enabling advertising features (Google Signals, Mixpanel ads) shifts to "share" |
| Crash reporting / observability | Service provider | None typical |
| Subscription / IAP management | Service provider | None typical |
| Customer support | Service provider | None typical |
| Payments / billing | Service provider | None typical |
| LLM / AI | Service provider | Without a DPA, ZDR agreement, or aggregator (Cloudflare AI Gateway, AWS Bedrock) the provider may use prompts to train; absence of any of these flips classification |
| Backend / DB / CDN / edge | Service provider | None typical |
| Push notifications | Service provider | OneSignal, Braze, etc. offer cross-customer behavioral analytics — "share" if enabled |
| Mobile measurement / attribution | Independent third party / "share" | Default is "share" because attribution SDKs typically cross-correlate data across customers. Some MMPs offer a "limited data use" mode that restores service-provider status |
| Advertising networks | Independent third party / "share" | Always |
| Email / SMS marketing | Service provider | None typical |
| Social-auth providers | Service provider | Facebook Login has additional disclosures around data Facebook receives independently |

**The takeaway.** If your app uses only analytics, crash, subscription, infrastructure, and LLM SDKs under their default DPAs (with ZDR for the LLM or via an aggregator), you can usually claim "no sale, no share" honestly. Adding any attribution SDK (AppsFlyer, Adjust, Branch, etc.) or any ad network flips you into "share" territory, and the policy must include the CCPA "Do Not Sell or Share My Personal Information" notice plus the GPC honor commitment.

---

## Analytics

### Firebase Analytics / Google Analytics for Firebase
- **Entity:** Google LLC (USA) — operated by Google Ireland Ltd in the EEA.
- **Data:** Pseudonymous Firebase Instance IDs, device model and OS, app version, country/locale, custom events you log (which often include user IDs and event parameters).
- **Disclosure paragraph:**
  > *We use Firebase Analytics by Google to understand how users interact with the app. Firebase Analytics receives a pseudonymous instance ID, device and OS information, app version, country, locale, and the events we instrument (such as "completed onboarding"). We have configured Firebase Analytics to anonymise IP addresses and to refrain from using the data for Google's own advertising purposes. Firebase's privacy disclosures: <https://firebase.google.com/support/privacy>.*
- **Classification:** Service provider by default; "share" under CCPA if you enable Google Signals / cross-device or advertising-personalisation.
- **App Privacy:** Usage Data → Product Interaction; Identifiers → User ID, Device ID; Diagnostics.

### Mixpanel
- **Entity:** Mixpanel, Inc. (USA).
- **Data:** Distinct ID (pseudonymous), device and OS, IP (used to derive coarse location), events and event properties (which may include account ID and other identifiers you send).
- **Disclosure:**
  > *We use Mixpanel for product analytics. Mixpanel receives a pseudonymous distinct ID, your device and OS information, your approximate location (derived from IP), and the in-app events we record. We do not send personally identifiable fields (such as your email address) to Mixpanel except where necessary to provide the service. Mixpanel's privacy policy: <https://mixpanel.com/legal/privacy-policy/>.*
- **Classification:** Service provider.
- **App Privacy:** Usage Data → Product Interaction; Identifiers; Diagnostics.

### Amplitude
- **Entity:** Amplitude, Inc. (USA).
- **Data:** Amplitude device ID, user ID (if you set one), event data, country/region.
- **Disclosure:**
  > *We use Amplitude for product analytics. Amplitude receives an Amplitude-issued device ID, your in-app events, and the country/region derived from your IP. We do not enable Amplitude's advertising or attribution features. Amplitude's privacy policy: <https://amplitude.com/privacy>.*
- **Classification:** Service provider.

### Segment (now Twilio Segment)
- **Entity:** Twilio Inc. (USA).
- **Data:** Pass-through router for the data you send. Identifies users by an anonymousId and userId of your choosing.
- **Disclosure:**
  > *We use Segment as a data router to forward analytics events to our downstream tools. Segment receives the event payloads we generate and forwards them to providers we have configured. Segment's privacy policy: <https://segment.com/legal/privacy/>.*
- **Classification:** Service provider.

### PostHog
- **Entity:** PostHog Inc. (USA), with EU and UK options.
- **Data:** Distinct ID, events, session recordings (if enabled).
- **Disclosure:**
  > *We use PostHog for product analytics{{#if uses_session_recording}}, including session recordings of in-product interactions (we redact form inputs and other sensitive fields){{/if}}. PostHog receives a pseudonymous distinct ID, your in-app events, and your device and OS information. We use PostHog's [self-hosted / EU / US] deployment. PostHog's privacy policy: <https://posthog.com/privacy>.*
- **Classification:** Service provider.

### Heap, FullStory, Hotjar, Smartlook
- **Entity:** Various (US-based).
- **Data:** Detailed interaction recording, sometimes including DOM snapshots and session replays.
- **Disclosure:**
  > *We use [Heap / FullStory / Hotjar / Smartlook] to record and analyse user interactions, including session replays. We mask form inputs and other sensitive fields. We use this only to debug and improve the user experience. [Provider]'s privacy policy: [URL].*
- **Classification:** Service provider; but be careful — session replays of any user-supplied field require careful masking, and some attorneys consider unmasked replays "wiretapping" under state two-party-consent laws (CIPA litigation).

---

## Crash reporting / observability

### Firebase Crashlytics
- **Entity:** Google LLC.
- **Data:** Crash stack traces, device model and OS, app version, optional custom keys/logs, a pseudonymous Crashlytics ID.
- **Disclosure:**
  > *We use Firebase Crashlytics to record app crashes. Crashlytics receives stack traces, device and OS information, app version, and the breadcrumbs we log to help us diagnose. We do not include personally identifiable fields in our crash logs. Firebase's privacy disclosures: <https://firebase.google.com/support/privacy>.*

### Sentry
- **Entity:** Functional Software, Inc. (USA), EU hosting available.
- **Data:** Error events with stack traces, breadcrumbs, device/OS, optional user context (user ID, email, IP — but only if you send them).
- **Disclosure:**
  > *We use Sentry to capture and triage application errors. Sentry receives error stack traces, breadcrumbs, and device and OS information. We send a pseudonymous user identifier to help us correlate errors but do not send personally identifiable fields. Sentry's privacy policy: <https://sentry.io/privacy/>.*

### Bugsnag
- **Entity:** SmartBear Software (USA).
- **Data:** Similar to Sentry — errors, breadcrumbs, device/OS, optional user context.
- **Disclosure:**
  > *We use Bugsnag for error monitoring. Bugsnag receives stack traces, breadcrumbs, and device and OS information when our app encounters an error. Bugsnag's privacy notice: <https://smartbear.com/privacy/>.*

### Datadog RUM, New Relic Mobile, Instabug, AppDynamics, Rollbar, Embrace
- Substitute the provider name and URL — same disclosure pattern.

---

## Mobile Measurement Partners (Attribution)

### AppsFlyer
- **Entity:** AppsFlyer Ltd. (Israel).
- **Data:** IDFA (with ATT permission), IDFV, IP address, install/launch timestamps, source app/website (referrer), in-app conversion events.
- **Disclosure:**
  > *We use AppsFlyer to measure the effectiveness of our marketing campaigns. AppsFlyer receives your IDFA (if you have granted App Tracking Transparency permission), your IDFV, your IP address, install and launch timestamps, the referring source, and the in-app conversion events we send. AppsFlyer's privacy policy: <https://www.appsflyer.com/legal/services-privacy-policy/>.*
- **CCPA classification (important — be honest):** When the data flow is from your app **to AppsFlyer** with the IDFA and conversion events, and AppsFlyer is matching that against installs across other publishers and ad networks, the right classification is **"share"** under Cal. Civ. Code § 1798.140(ah) — this is cross-context behavioral advertising measurement. Label it as a "share" in the CCPA section table and offer the opt-out. If the app has *also* declined ATT and AppsFlyer is operating in SKAdNetwork-only mode (no IDFA, no IP-level fingerprint), the data flow is no longer linked to the user and the "share" classification doesn't attach — but the policy should still describe the option honestly. Treating all attribution as a non-"share" service-provider relationship is the most common compliance mistake in this category and the FTC has signaled scrutiny of it.

### Adjust
- **Entity:** Adjust GmbH (Germany), part of AppLovin.
- **Data:** Similar to AppsFlyer.
- **Disclosure:**
  > *We use Adjust for attribution. Adjust receives your IDFA (if granted), IDFV, IP, install metadata, and conversion events. Adjust's privacy policy: <https://www.adjust.com/terms/privacy-policy/>.*

### Branch, Singular, Kochava, Tenjin
- Substitute and adapt. All operate as MMPs with similar data flows.

---

## Advertising / Monetisation

### Google AdMob / Google Ad Manager
- **Entity:** Google LLC.
- **Data:** IDFA / AAID, IP, app/page context, ad-interaction signals.
- **Disclosure:**
  > *We display ads using Google AdMob. AdMob may use your IDFA (with ATT permission), your IP, your device and OS, and information about your interaction with ads in order to show ads believed to be relevant to you, measure performance, and prevent fraud. You can opt out of personalised advertising in iOS Settings → Privacy & Security → Apple Advertising or in your Google Account ad settings at <https://adssettings.google.com/>. Google's privacy policy: <https://policies.google.com/privacy>.*
- **Classification:** "Sale" and "share" under CCPA (cross-context behavioural advertising).

### Meta Audience Network
- **Entity:** Meta Platforms, Inc. (USA).
- **Disclosure:**
  > *We display ads via Meta Audience Network. Meta receives your IDFA (with ATT permission), device and OS information, and ad interaction signals. Meta's privacy policy: <https://www.facebook.com/about/privacy>.*

### AppLovin MAX
- **Entity:** AppLovin Corporation (USA).
- **Disclosure:**
  > *We use AppLovin MAX to mediate in-app advertising. AppLovin receives identifiers (with ATT permission), device information, and ad performance data. AppLovin's privacy policy: <https://www.applovin.com/privacy/>.*

### Unity Ads / Unity LevelPlay (ironSource), Mintegral, Vungle (Liftoff), TikTok Pangle, Chartboost
- Same pattern; each is a "sale" / "share" under CCPA when used for personalised advertising.

---

## Push & Engagement

### Firebase Cloud Messaging (FCM)
- **Entity:** Google LLC.
- **Data:** FCM token, message payload.
- **Disclosure:**
  > *We use Firebase Cloud Messaging to deliver push notifications. FCM receives a per-installation push token and the contents of each notification we send. Firebase's privacy disclosures: <https://firebase.google.com/support/privacy>.*

### OneSignal
- **Entity:** OneSignal, Inc. (USA).
- **Data:** OneSignal Player ID, push token, device/OS, optional tags you set.
- **Disclosure:**
  > *We use OneSignal to manage and deliver push notifications. OneSignal receives a Player ID, your push token, device and OS information, and any tags we set to segment notifications. OneSignal's privacy policy: <https://onesignal.com/privacy_policy>.*

### Iterable, Braze, CleverTap, Airship, Customer.io, MoEngage, Pushwoosh
- Each is similar — substitute name and URL.

---

## Subscriptions / IAP

### RevenueCat
- **Entity:** RevenueCat, Inc. (USA).
- **Data:** RevenueCat App User ID (anonymous or one you set), purchase records, subscription state, device info.
- **Disclosure:**
  > *We use RevenueCat to manage subscriptions and in-app purchases. RevenueCat receives a per-installation App User ID, your purchase and subscription records, and basic device information so we can correctly entitle you to features you have paid for. RevenueCat's privacy policy: <https://www.revenuecat.com/privacy>.*

### Adapty, Qonversion, Superwall, Apphud, Nami, Glassfy
- Same pattern.

---

## Auth / Identity

### Sign in with Apple
- **Entity:** Apple Inc.
- **Data:** A per-app stable unique identifier, the name (if you share it), the email address (real or per-app private relay).
- **Disclosure:**
  > *When you Sign in with Apple, we receive a stable unique identifier for your account, your name (if you choose to share it), and an email address — which may be a per-app private relay address if you select "Hide My Email". We do not receive your Apple ID password. You can revoke access at any time in iOS Settings → Apple Account → Sign in with Apple.*

### Google Sign-In
- **Entity:** Google LLC.
- **Disclosure:**
  > *When you sign in with Google, we receive your Google account's unique identifier, name, email address, and profile photo. We do not receive your Google password. You can revoke this connection in your Google Account at <https://myaccount.google.com/permissions>.*

### Facebook Login / Meta SDK
- **Entity:** Meta Platforms, Inc.
- **Disclosure:**
  > *When you log in with Facebook, we receive your Facebook user ID, name, email address (if you grant permission), and profile photo. We do not post to your Facebook account without your action. Meta's privacy policy: <https://www.facebook.com/about/privacy>.*

### Auth0, Okta, Clerk, Stytch, Supabase Auth, Firebase Authentication
- Each is a service provider/processor. Disclose as the auth provider:
  > *We use [Provider] to manage user authentication. [Provider] receives your email address (or other identifier), a hashed password (if you use email/password sign-in), and your session token. [Provider]'s privacy policy: [URL].*

---

## Backend-as-a-Service / Realtime / Storage

### Firebase Realtime Database / Firestore / Cloud Functions / Cloud Storage
- **Entity:** Google LLC.
- **Disclosure:**
  > *Our backend runs on Google Firebase. Firebase stores the application data you create — including your account record, your content, and operational logs — on Google Cloud infrastructure. Firebase's privacy disclosures: <https://firebase.google.com/support/privacy>.*

### Supabase, AWS Amplify, Parse, Back4App, Hasura
- Same pattern with provider substituted.

### AWS, GCP, Azure, Vercel, Cloudflare, Fly.io, Render, Netlify, Heroku, DigitalOcean
- These are sub-processors of your own backend. Disclose at least the primary cloud provider:
  > *We host our backend and store user data on [AWS / GCP / Azure / Vercel / Cloudflare / Fly.io / ...] in [region]. [Provider] acts as a sub-processor and is bound by contract to process data only on our instructions.*

---

## Customer support / Feedback

### Intercom
- **Entity:** Intercom, Inc. (USA), Intercom R&D Unlimited Company (Ireland) for the EEA.
- **Data:** Email, name, in-app conversation content, device/OS, IP, custom attributes you send.
- **Disclosure:**
  > *We use Intercom to provide in-app customer support. Intercom receives your name, email, conversation content, device and OS information, and any custom attributes we send (such as your subscription tier and the date you signed up). Intercom's privacy policy: <https://www.intercom.com/legal/privacy>.*

### Zendesk, Helpshift, Crisp, Sendbird, Helpscout
- Same pattern.

---

## Payments

### Stripe
- **Entity:** Stripe, Inc. (USA); Stripe Payments Europe Ltd (Ireland) for EEA.
- **Disclosure:**
  > *We use Stripe to process payments. When you make a purchase, Stripe receives your name, email, billing address, and payment card details. We never receive your full card number — only a token Stripe returns to us. Stripe's privacy policy: <https://stripe.com/privacy>.*

### PayPal, Square
- Same pattern.

---

## A/B Testing & Feature Flags

### Firebase Remote Config, LaunchDarkly, Optimizely, Statsig, Split.io, GrowthBook
- **Data:** A pseudonymous user/device identifier you supply, plus context attributes you choose to send.
- **Disclosure:**
  > *We use [Provider] to manage feature flags and run experiments. [Provider] receives a pseudonymous user identifier and the context attributes we choose to evaluate against. [Provider]'s privacy policy: [URL].*

---

## Maps & Location

### MapKit
- **Entity:** Apple. No third-party disclosure needed beyond Apple's general privacy policy.

### Google Maps SDK
- **Entity:** Google LLC.
- **Disclosure:**
  > *We use the Google Maps SDK to display maps and to provide location-based features. Google receives the map view requests we make and (for routing) the start and end points. Google Maps Platform privacy notice: <https://cloud.google.com/maps-platform/terms/maps-service-terms>.*

### Mapbox
- **Entity:** Mapbox, Inc. (USA).
- **Disclosure:**
  > *We use Mapbox to display maps. Mapbox receives the map view requests we make and may collect anonymous usage telemetry. Mapbox's privacy policy: <https://www.mapbox.com/legal/privacy>.*

---

## Email / SMS / Comms infrastructure

### SendGrid (Twilio), Postmark, Mailgun, Resend
- **Disclosure:**
  > *We use [Provider] to deliver transactional and marketing email. [Provider] receives the recipient's email address and the contents of each message we send.*

### Twilio (SMS)
- **Disclosure:**
  > *We use Twilio to deliver SMS messages. Twilio receives the recipient's phone number and the message contents.*

---

## AI / LLM Providers

### OpenAI
- **Entity:** OpenAI, L.L.C. (USA).
- **Disclosure:**
  > *When you use [AI_FEATURE_NAME], the prompts and inputs you provide are sent to OpenAI to generate a response. OpenAI's API does not use data submitted via the API to train its models. OpenAI retains prompts and outputs for up to 30 days to support abuse monitoring, then deletes them (zero-day retention is available on request). OpenAI's privacy policy: <https://openai.com/policies/row-privacy-policy/>.*

### Anthropic
- **Entity:** Anthropic, PBC (USA).
- **Disclosure:**
  > *When you use [AI_FEATURE_NAME], your inputs are sent to Anthropic to generate a response. Anthropic does not use API inputs or outputs to train its models. Anthropic retains data only as needed for abuse monitoring and security. Anthropic's privacy policy: <https://www.anthropic.com/legal/privacy>.*

### Google Vertex AI / Gemini API
- **Disclosure:**
  > *When you use [AI_FEATURE_NAME], your inputs are sent to Google's Gemini API via Vertex AI. Google does not use Vertex AI customer data to train its foundation models. Google's privacy policy: <https://policies.google.com/privacy>.*

### Mistral, Replicate, ElevenLabs, Hugging Face, Cohere, Groq, Together AI
- Same pattern — name + URL + retention + training-on-prompts policy.

---

## Other commonly seen

### TestFlight (Apple)
- **Disclosure:** N/A in production policy; mention only if relevant.

### Fingerprint.com / Fingerprint Pro
- **Disclosure:**
  > *We use Fingerprint to prevent fraud and account abuse. Fingerprint analyses signals about your device and network to generate a stable identifier that helps us recognise the same device across sessions. Fingerprint's privacy policy: <https://fingerprint.com/privacy-policy/>.*

### Persona / Onfido / Stripe Identity / Plaid Identity
- KYC providers. Each receives government IDs, selfies, biometric face-match data. Heavy disclosure required:
  > *We use [Provider] to verify your identity for [PURPOSE]. [Provider] receives your government-issued ID, a selfie, and (for face-match) a biometric template derived from comparing the selfie to the ID. [Provider] retains this data for [PERIOD]. [Provider]'s privacy policy: [URL]. By submitting documents you also consent to the collection and use of biometric data as defined in applicable state biometric laws including the Illinois Biometric Information Privacy Act.*

### Plaid (financial connections)
- **Disclosure:**
  > *To connect your financial accounts, we use Plaid. When you choose to connect an account, you authenticate directly with your financial institution via Plaid's interface; we never receive your bank credentials. Plaid retrieves account and transaction data per your authorisation and provides it to us. Plaid's privacy policy: <https://plaid.com/legal/#consumers>.*

---

## Catch-all template

For any SDK not listed here:

> *We use **[PROVIDER NAME]** for **[PURPOSE]**. [PROVIDER] receives **[DATA TYPES]**. [PROVIDER] is a **[service provider that processes data only on our instructions / third party acting as an independent controller]**. [PROVIDER]'s privacy policy: <[URL]>.*

When listing in the third-party table (Section 8 of the master template), use:

| Provider | Purpose | Data shared | Provider's policy |
|---|---|---|---|
| [Name] | [Purpose] | [Data] | [URL] |

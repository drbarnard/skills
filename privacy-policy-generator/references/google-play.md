# Google Play & Android privacy requirements

Load this reference if the target product has an Android version, or if the user is preparing for Google Play submission. The Apple analog is `apple-app-store.md`.

---

## 1. Google Play Privacy Policy requirement

Every app on Google Play that handles personal or sensitive user data **must** post a privacy policy URL in Play Console and **within the app**. Required for:
- Any app that handles personal or sensitive user data (Personal & Sensitive Information policy)
- Apps with permissions that access personal/sensitive data (Camera, Mic, Contacts, Location, etc.)
- Apps that target children (Designed for Families)
- Any app that requests sensitive permissions

The policy must:
- Be linked from the **Play Store listing** AND **within the app**
- Be hosted on a publicly accessible HTTPS URL
- Identify the developer
- Describe access, collection, use, and sharing of personal/sensitive user data
- Describe data retention and deletion practices

> Source: [Google Play User Data Policy](https://support.google.com/googleplay/android-developer/answer/10144311).

---

## 2. Data Safety section (the Play Store equivalent of App Privacy Details)

Mandatory since April 2022. Every Play submission requires completing the Data Safety form, which is shown on the Play Store listing.

### Data type categories (Play uses different taxonomy than Apple):

| Category | Subcategories |
|---|---|
| **Personal info** | Name, Email, User IDs, Address, Phone, Race & Ethnicity, Political/Religious Views, Sexual Orientation, Other |
| **Financial info** | Payment info, Purchase history, Credit score, Other |
| **Health and fitness** | Health info, Fitness info |
| **Messages** | Emails, SMS/MMS, Other in-app messages |
| **Photos and videos** | Photos, Videos |
| **Audio files** | Voice/sound recordings, Music files, Other audio files |
| **Files and docs** | Files and docs |
| **Calendar** | Calendar events |
| **Contacts** | Contacts |
| **App activity** | App interactions, In-app search history, Installed apps, Other user-generated content, Other actions |
| **Web browsing** | Web browsing history |
| **App info and performance** | Crash logs, Diagnostics, Other app performance data |
| **Device or other IDs** | Device or other IDs |
| **Location** | Approximate location, Precise location |

### Each data type requires a declaration of:
1. **Whether it's collected** — does it leave the device?
2. **Whether it's shared** with third parties
3. **Whether collection is optional** for the user
4. **Purposes**: App functionality, Analytics, Developer communications, Advertising or marketing, Fraud prevention security and compliance, Personalisation, Account management
5. **Whether the data is encrypted in transit**
6. **Whether the user can request deletion**
7. **Whether the data type is required or optional**

### Privacy-policy implication

The Data Safety declarations must match what the privacy policy says. Google's automated review compares the two and rejects mismatches.

---

## 3. Account deletion (Google Play requirement)

Effective **May 31, 2024**, Google Play requires all apps that allow account creation to provide both:
1. **In-app** account deletion
2. **Web-based** account deletion (accessible without re-downloading the app)

The web URL must be discoverable from the app's Play Store listing. Privacy policy must describe how to exercise this right.

> Source: [Google Play User Data Deletion policy](https://support.google.com/googleplay/android-developer/answer/13327111).

---

## 4. Android permissions and runtime requests

For every "dangerous" permission, Android shows a runtime prompt the first time the app accesses it. The privacy policy should align with both:
- The `AndroidManifest.xml` permissions declared
- The strings shown in the runtime prompts (`android:label` on the permission)

### Key dangerous permissions:
| Permission | Privacy policy implication |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Disclose location use; precise vs coarse |
| `ACCESS_BACKGROUND_LOCATION` | Disclose background location explicitly (Android requires a separate prompt) |
| `CAMERA` | Disclose camera use |
| `RECORD_AUDIO` | Disclose mic capture, processing |
| `READ_CONTACTS` / `WRITE_CONTACTS` / `GET_ACCOUNTS` | Disclose contacts access; explicitly state if you upload them |
| `READ_CALENDAR` / `WRITE_CALENDAR` | Disclose calendar access |
| `READ_PHONE_STATE` / `CALL_PHONE` | Disclose phone state access; rare in modern apps |
| `READ_SMS` / `SEND_SMS` / `RECEIVE_SMS` | Disclose SMS access; subject to special Play Store policy |
| `READ_CALL_LOG` / `WRITE_CALL_LOG` | Disclose; subject to special Play Store policy |
| `BODY_SENSORS` | Disclose heart rate / fitness sensor data |
| `ACTIVITY_RECOGNITION` | Disclose activity inference |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` (pre-Android 11) | Disclose storage access; rarely needed in modern apps |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` / `READ_MEDIA_AUDIO` (Android 13+) | Disclose photo/video/audio library access |
| `POST_NOTIFICATIONS` (Android 13+) | Disclose notification delivery |
| `BLUETOOTH_SCAN` / `BLUETOOTH_ADVERTISE` / `BLUETOOTH_CONNECT` | Disclose Bluetooth peer scanning |
| `NEARBY_WIFI_DEVICES` | Disclose nearby device discovery |
| `USE_BIOMETRIC` | Biometric authentication — on-device; minimal disclosure |
| `USE_FINGERPRINT` (legacy) | Same |
| `READ_HEALTH_RECORDS` / `WRITE_HEALTH_RECORDS` (Health Connect) | Disclose health data; equivalent to HealthKit |

### Special permissions and Play policy

Some permissions require additional Play Console disclosures and use-case approval:
- **SMS/Call Log** — only for default-handler apps or specific approved categories. Subject to declaration form.
- **All Files Access (`MANAGE_EXTERNAL_STORAGE`)** — only for file-management apps. Subject to declaration.
- **Accessibility** — only for accessibility-purpose apps. Subject to special review.
- **Foreground Service** — must declare type and justify.

---

## 5. Advertising ID (AAID)

Android's Advertising ID is analogous to iOS's IDFA. Since Android 13, users can delete their AAID entirely (returns all zeros).

Privacy-policy implication:
- Disclose AAID use
- Disclose how to opt out (Settings → Privacy → Ads)
- Disclose third-party recipients

Google has not implemented an ATT-equivalent consent prompt — instead, AAID continues to be available by default with user opt-out via settings.

---

## 6. Health Connect

Android's Health Connect is the analog to Apple HealthKit. The privacy policy must disclose:
- Which Health Connect data types are read/written
- Purposes
- Whether shared with third parties
- Retention

Google Play has Health Connect-specific declaration requirements.

---

## 7. Children — Designed for Families program

Apps targeting children or families must:
- Comply with **COPPA** + other laws
- Self-certify use of [approved Ads SDKs](https://support.google.com/googleplay/android-developer/answer/9889902) that meet the Families Ads & Monetization requirements
- Use only the [approved Ads SDKs for Families](https://support.google.com/googleplay/android-developer/answer/9888379)
- Specify a target age range in Play Console
- Comply with the Families Policy on user data
- Privacy policy must comply with COPPA notice requirements (see `childrens-privacy.md`)

---

## 8. Special policies to be aware of

- **Personal Loans App policy** — strict data collection and use limits
- **Health Apps policy** — Health Connect requirements
- **News policy** — disclosure of publisher
- **Government Services policy** — restricted to verified developers
- **Government Apps policy** — additional disclosure
- **Sensitive Events policy** — restrictions on monetisation around tragedies
- **Personal & Sensitive Information policy** — broad data-handling rules
- **Permissions and APIs that Access Sensitive Information policy** — minimisation rule

---

## 9. Pre-flight checklist for Android apps

- [ ] Host the privacy policy at a public HTTPS URL
- [ ] Paste the URL into Play Console → Store presence → Main store listing → Privacy Policy
- [ ] Complete the Data Safety form to match the policy
- [ ] Implement in-app and web-based account deletion (May 2024+ requirement)
- [ ] Add the deletion URL to Play Console → App content → Data deletion
- [ ] Audit `AndroidManifest.xml` against the policy; remove unused permissions
- [ ] Provide runtime permission rationale strings aligned with the policy
- [ ] If targeting families: certify ad SDKs, set target age range
- [ ] If using Health Connect: complete the declaration form
- [ ] If using sensitive permissions (SMS, Call Log, All Files): complete declaration forms
- [ ] Test the data deletion flow end to end

---

## Sources

- [Google Play User Data Policy](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Google Play Data Safety](https://support.google.com/googleplay/android-developer/answer/10787469)
- [Data Deletion (account deletion)](https://support.google.com/googleplay/android-developer/answer/13327111)
- [Permissions & APIs that Access Sensitive Information](https://support.google.com/googleplay/android-developer/answer/9888170)
- [Families Policy](https://support.google.com/googleplay/android-developer/answer/9893335)
- [Health Connect](https://developer.android.com/health-and-fitness/guides/health-connect)

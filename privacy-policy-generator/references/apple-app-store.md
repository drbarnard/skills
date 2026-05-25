# Apple App Store privacy requirements

Comprehensive reference for iOS-specific privacy obligations that affect what a privacy policy must say. Last verified against publicly available Apple documentation, App Store Review Guidelines, and the 2024–2025 Privacy Manifest enforcement.

Load this reference whenever the target product is an iOS app.

---

## 1. App Store Review Guideline 5.1 — Privacy

Apple's [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) Section 5.1 governs privacy. Apps that fail Section 5.1 are routinely rejected.

### 5.1.1 Data Collection and Storage

**5.1.1(i) Privacy Policies** — **All apps must include a link to their privacy policy** in the App Store Connect metadata field and within the app in an easily accessible manner. The policy must:
- Identify what data the app/service collects, how it is collected, and all uses of that data
- Confirm that any third party with whom the app shares data (consistent with these Guidelines) — see Section 5.1.2 — will provide the same or equal protection of user data as stated in the app's privacy policy and required by these Guidelines
- Explain its data retention/deletion policies and describe how a user can revoke consent and/or request deletion of the user's data

**5.1.1(ii) Permission** — Apps that collect user or usage data must secure user consent for the collection. If a user does not provide permission, the app must work, just without the user-specific features that require that permission.

**5.1.1(iii) Data Minimization** — Apps should only request access to data relevant to the core functionality of the app and should only collect and use data that is required to accomplish the relevant task.

**5.1.1(iv) Access** — Apps must respect the user's permission settings and not attempt to manipulate, trick, or force people to consent to unnecessary data access. For example, apps that include the ability to post photos to a social network must not also require microphone access before allowing the user to upload photos.

**5.1.1(v) Account Sign-In** — If your app doesn't include significant account-based features, let people use it without a log-in. Apps may not require users to enter personal information to function, except when directly relevant to the core functionality of the app or required by law.

**5.1.1(v) Account Deletion** — Apps that support account creation **must also offer account deletion within the app**. This requirement has been in force since **June 30, 2022**. The deletion path must be easy to find, the account record (and the personal data associated with it) must be deleted (not merely deactivated), and the privacy policy must explain the process and any retention exceptions. (Some categories of regulated data — financial records, etc. — may be retained as required by law.)

**5.1.1(vi) Developer Identity** — Developers that use their apps to surreptitiously collect or use data in unauthorised ways will be removed from the Apple Developer Program.

### 5.1.2 Data Use and Sharing

Apps may not contact users using information collected via Contacts or Photos APIs except at the explicit initiative of that user on an individualised basis. Apps must clearly identify themselves, the purpose of the contact, and provide the user with a clear method of declining further contact.

Apps may not use information from Contacts, Photos, or other APIs that access user data to build a contact database for their own use or for sale/distribution to third parties.

Apps may not attempt to surreptitiously build a user profile based on collected data.

Data collected from apps may only be shared with third parties to improve the app or serve advertising (in compliance with the Apple Developer Program License Agreement). Apps that share user data without user consent or otherwise complying with data privacy laws may be removed from sale.

### 5.1.3 Health and Health Research

Apps that work with HealthKit or HomeKit are subject to additional rules:
- HealthKit-using apps **may not use HealthKit APIs to advertise or other use-based data mining** purposes other than improving health, medical, and fitness management, or for the purpose of medical research
- HealthKit data may not be disclosed to third parties for advertising or other data mining
- Apps **must have a privacy policy** explaining what data is being collected and how it will be used (it is required, not optional)
- Health research apps must use Institutional Review Boards (IRBs), get informed consent, and submit a Research Health Kit form

### 5.1.4 Kids Category

Apps in the Kids Category have additional requirements:
- They may not include behavioural advertising (i.e., advertising based on a user's activity within the app)
- They may not include third-party analytics or third-party advertising
- They must comply with applicable children's privacy statutes, including **COPPA** and the GDPR
- The privacy policy must comply with COPPA's specific notice requirements (see `childrens-privacy.md`)
- The age screen must be neutral (not encouraging a child to misrepresent their age)

### 5.1.5 Location Services

Apps must:
- Request permission only when the app clearly needs location data
- Use location services only for legitimate purposes
- Not store location data in violation of applicable law
- Not use location for emergency or life-saving services unless capable of accurate and timely response

---

## 2. App Privacy Details (Privacy Nutrition Labels)

The App Privacy Details are the "nutrition labels" displayed on the App Store. **You must complete the questionnaire in App Store Connect for every new app, every app update, and any time your data practices change.** The fields you select must match what your privacy policy says.

### 2.1 The 14 data type categories

| Category | Subcategories |
|---|---|
| **Contact Info** | Name; Email Address; Phone Number; Physical Address; Other User Contact Info |
| **Health & Fitness** | Health; Fitness |
| **Financial Info** | Payment Info; Credit Info; Other Financial Info |
| **Location** | Precise Location; Coarse Location |
| **Sensitive Info** | Sensitive Info (racial/ethnic origin, sexual orientation, pregnancy/childbirth, disability, religious/philosophical belief, trade union membership, political opinion, genetic information, biometric data) |
| **Contacts** | Contacts |
| **User Content** | Emails or Text Messages; Photos or Videos; Audio Data; Gameplay Content; Customer Support; Other User Content |
| **Browsing History** | Browsing History (content viewed outside the app) |
| **Search History** | Search History |
| **Identifiers** | User ID; Device ID |
| **Purchases** | Purchase History |
| **Usage Data** | Product Interaction; Advertising Data; Other Usage Data |
| **Diagnostics** | Crash Data; Performance Data; Other Diagnostic Data |
| **Surroundings** | Environment Scanning (e.g., ARKit's depth and mesh data of the surroundings) |
| **Body** | Hands; Head |

> Sources: Apple's [App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/) page; WWDC22 session 10167 "Create your Privacy Nutrition Label".

### 2.2 Data use purposes (6 options)

For each data type collected, you indicate one or more purposes:

1. **Third-Party Advertising** — displaying third-party ads or sharing data with entities that display third-party ads
2. **Developer's Advertising or Marketing** — displaying first-party ads, sending marketing communications, sharing data for your own ads
3. **Analytics** — evaluating user behaviour, understanding feature effectiveness, planning new features, measuring audience size/characteristics (excluding crash and other diagnostic data necessary for app functionality)
4. **Product Personalisation** — customising what the user sees (recommended products, posts, suggestions)
5. **App Functionality** — authentication, enabling features, fraud prevention, security, server uptime, crash prevention, scalability, performance, customer support
6. **Other Purposes** — purposes not listed above (you must describe)

### 2.3 Three data classifications

Each data type is also classified as:

- **Data Used to Track You** — data linked with third-party data for targeted advertising, measurement, or shared with a data broker. Requires App Tracking Transparency permission.
- **Data Linked to You** — data linked to the user's identity (e.g., via account, device ID, or other identifier) by you or your partners
- **Data Not Linked to You** — data not associated with the user's identity (truly de-identified)

### 2.4 Apple's definition of "tracking"

> "Tracking" refers to linking data collected from your app about a particular end-user or device — such as a user ID, device ID, or profile — with Third-Party Data for targeted advertising or advertising measurement purposes, or sharing data collected from your app about a particular end-user or device with a data broker.

**Third-Party Data** = any data about an end-user or device collected from apps, websites, or offline properties not owned by you.

**Examples of tracking:**
- Displaying targeted ads based on user data from other companies' apps/websites
- Sharing location, email, or other identifiers with data brokers
- Sharing email lists or identifiers with ad networks for retargeting / look-alike audiences
- Using SDKs that combine your app's user data with other apps' data for targeted ads

**NOT tracking:**
- Data linked solely on-device (never sent off-device)
- Data sent to a data broker only for fraud detection / prevention or security
- Data used as a consumer reporting agency for credit reporting

> Source: [User Privacy and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/).

### 2.5 What the privacy policy must say (App Privacy Details mapping)

For every category checked in the App Privacy Details questionnaire, the privacy policy must:
- Describe what specific data is collected (within that category)
- Describe why it's collected (the purpose)
- Identify which third parties (if any) receive it
- Explain how the user can exercise rights over it

Inconsistency between the App Privacy Details and the privacy policy is itself a violation — Apple has rejected apps where the policy was silent on data the questionnaire said was collected, and vice versa.

---

## 3. Privacy Manifests (`PrivacyInfo.xcprivacy`)

Privacy Manifests were introduced in **iOS 17** and have been **required for new apps and app updates submitted to App Store Connect since May 1, 2024**. Every iOS app, plus every third-party SDK on Apple's commonly-used SDKs list, must ship one.

> Sources: [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files); [Adding a privacy manifest to your app or third-party SDK](https://developer.apple.com/documentation/bundleresources/adding-a-privacy-manifest-to-your-app-or-third-party-sdk).

### 3.1 File structure

`PrivacyInfo.xcprivacy` is a property list with four top-level keys:

| Key | Type | Purpose |
|---|---|---|
| `NSPrivacyTracking` | Boolean | True if the app/SDK uses data for tracking (as Apple defines it). |
| `NSPrivacyTrackingDomains` | Array of strings | Domain names that connect for tracking purposes; calls to these are blocked unless ATT permission is granted. |
| `NSPrivacyCollectedDataTypes` | Array of dictionaries | The data types collected — must match what's declared in App Privacy Details. |
| `NSPrivacyAccessedAPITypes` | Array of dictionaries | The Required Reason APIs the app/SDK uses + the reason code. |

### 3.2 NSPrivacyCollectedDataTypes

Each entry is a dictionary:

```xml
<dict>
    <key>NSPrivacyCollectedDataType</key>
    <string>NSPrivacyCollectedDataTypeEmailAddress</string>
    <key>NSPrivacyCollectedDataTypeLinked</key>
    <true/>
    <key>NSPrivacyCollectedDataTypeTracking</key>
    <false/>
    <key>NSPrivacyCollectedDataTypePurposes</key>
    <array>
        <string>NSPrivacyCollectedDataTypePurposeAppFunctionality</string>
        <string>NSPrivacyCollectedDataTypePurposeAnalytics</string>
    </array>
</dict>
```

The data type identifiers follow Apple's NSPrivacyCollectedDataType taxonomy — there are roughly 30, mapping to the 14 App Privacy Details categories. Representative identifiers: `NSPrivacyCollectedDataTypeName`, `NSPrivacyCollectedDataTypeEmailAddress`, `NSPrivacyCollectedDataTypePhoneNumber`, `NSPrivacyCollectedDataTypePhysicalAddress`, `NSPrivacyCollectedDataTypeOtherContactInfo`, `NSPrivacyCollectedDataTypeHealth`, `NSPrivacyCollectedDataTypeFitness`, `NSPrivacyCollectedDataTypePaymentInfo`, `NSPrivacyCollectedDataTypeCreditInfo`, `NSPrivacyCollectedDataTypeOtherFinancialInfo`, `NSPrivacyCollectedDataTypePreciseLocation`, `NSPrivacyCollectedDataTypeCoarseLocation`, `NSPrivacyCollectedDataTypeSensitiveInfo`, `NSPrivacyCollectedDataTypeContacts`, `NSPrivacyCollectedDataTypeEmailsOrTextMessages`, `NSPrivacyCollectedDataTypePhotosOrVideos`, `NSPrivacyCollectedDataTypeAudioData`, `NSPrivacyCollectedDataTypeGameplayContent`, `NSPrivacyCollectedDataTypeCustomerSupport`, `NSPrivacyCollectedDataTypeOtherUserContent`, `NSPrivacyCollectedDataTypeBrowsingHistory`, `NSPrivacyCollectedDataTypeSearchHistory`, `NSPrivacyCollectedDataTypeUserID`, `NSPrivacyCollectedDataTypeDeviceID`, `NSPrivacyCollectedDataTypePurchaseHistory`, `NSPrivacyCollectedDataTypeProductInteraction`, `NSPrivacyCollectedDataTypeAdvertisingData`, `NSPrivacyCollectedDataTypeOtherUsageData`, `NSPrivacyCollectedDataTypeCrashData`, `NSPrivacyCollectedDataTypePerformanceData`, `NSPrivacyCollectedDataTypeOtherDiagnosticData`, `NSPrivacyCollectedDataTypeEnvironmentScanning`, `NSPrivacyCollectedDataTypeHands`, `NSPrivacyCollectedDataTypeHead`, `NSPrivacyCollectedDataTypeOtherDataTypes`.

Purpose identifiers: `NSPrivacyCollectedDataTypePurposeThirdPartyAdvertising`, `NSPrivacyCollectedDataTypePurposeDeveloperAdvertising`, `NSPrivacyCollectedDataTypePurposeAnalytics`, `NSPrivacyCollectedDataTypePurposeProductPersonalization`, `NSPrivacyCollectedDataTypePurposeAppFunctionality`, `NSPrivacyCollectedDataTypePurposeOther`.

### 3.3 NSPrivacyAccessedAPITypes — the Required Reason API list

Apple defines five API categories that have been used for fingerprinting. Every use must be paired with one of Apple's pre-approved reason codes. Using a Required Reason API without a declared reason will cause the app to be rejected at submission (error `ITMS-91053` — Missing API declaration).

Each entry:

```xml
<dict>
    <key>NSPrivacyAccessedAPIType</key>
    <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
    <key>NSPrivacyAccessedAPITypeReasons</key>
    <array>
        <string>CA92.1</string>
    </array>
</dict>
```

#### Category: `NSPrivacyAccessedAPICategoryFileTimestamp`

APIs that access file metadata (creation date, modification date, last-access date). Examples: `getattrlist(_:_:_:_:_:)`, `getattrlistbulk`, `fgetattrlist`, `stat`, `fstat`, `lstat`, `fstatat`, `NSFileCreationDate`, `NSFileModificationDate`, `NSURLAttributeModificationDateKey`, `NSURLContentAccessDateKey`, `NSURLContentModificationDateKey`, `NSURLCreationDateKey`.

Approved reasons:
- **DDA9.1** — Display file timestamps to the person using the device.
- **C617.1** — Access the timestamps, size, or other metadata of files inside the app container, app group container, or the app's CloudKit container.
- **3B52.1** — Access the timestamps, size, or other metadata of files or directories that the user specifically granted access to, such as using a document picker view controller.
- **0A2A.1** — Access timestamps for the purpose of implementing functionality necessary for use of the app or third-party SDK by the user.

#### Category: `NSPrivacyAccessedAPICategorySystemBootTime`

APIs that access the system boot time. Examples: `systemUptime`, `mach_absolute_time()`.

Approved reasons:
- **35F9.1** — Access the system boot time to measure the amount of time that has elapsed between events that occurred within the app, or to perform calculations to enable timers.
- **8FFB.1** — Access the system boot time to calculate absolute timestamps for events that occurred within the app, such as events related to the UIKit or AVFAudio frameworks.
- **3D61.1** — Access the system boot time to implement core functionality, such as a security feature, for the user.

#### Category: `NSPrivacyAccessedAPICategoryDiskSpace`

APIs that access disk space information. Examples: `volumeAvailableCapacityKey`, `volumeAvailableCapacityForImportantUsageKey`, `volumeAvailableCapacityForOpportunisticUsageKey`, `volumeTotalCapacityKey`, `systemFreeSize`, `systemSize`, `statfs`, `statvfs`, `fstatfs`, `fstatvfs`, `getattrlist`, `fgetattrlist`, `getattrlistat`.

Approved reasons:
- **85F4.1** — Display disk-space information to the person using the device. The information may be displayed in the app's UI or shared with the user in a report.
- **E174.1** — Check whether there is sufficient disk space to write files, or to check whether the disk space is low so that the app can delete files when the disk space is low.
- **7D9E.1** — Detect whether disk space is low to enable the app to send the user's content to another device, such as a server or external storage device, before the disk space becomes too low to continue normal operation.
- **B728.1** — Access disk space to implement core functionality, such as a feature that allows the user to manage files.

#### Category: `NSPrivacyAccessedAPICategoryActiveKeyboards`

APIs that access the list of active keyboards. Example: `UITextInputMode.activeInputModes`.

Approved reasons:
- **3EC4.1** — Provide a custom keyboard to the user.
- **54BD.1** — The app is a Custom Keyboard app, and the access is used to provide functionality, customise the appearance, or improve the user experience of the custom keyboard.

#### Category: `NSPrivacyAccessedAPICategoryUserDefaults`

APIs in the `UserDefaults` family.

Approved reasons:
- **CA92.1** — Access user defaults to read and write information that is only accessible to the app itself.
- **1C8F.1** — Access user defaults to read and write information that is accessible across apps from the same app group as the app itself.
- **C56D.1** — Access user defaults to read information accessible across the apps in the same app group, with App Groups specified in the entitlements.
- **AC6B.1** — Access user defaults to read keys that are managed by `NSGlobalDomain` and shared by all apps on the device (the key being read must not have been written to by the app itself).

> Sources: [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api); [Apple's privacy requirements](https://bugfender.com/blog/apple-privacy-requirements/).

### 3.4 Third-party SDKs and the Commonly Used SDKs list

Apple maintains a list of [SDKs commonly used in third-party tracking](https://developer.apple.com/support/third-party-SDK-requirements). Every SDK on this list **must ship a privacy manifest and a signature**. Examples on the list:

- Firebase / FirebaseAnalytics / FirebaseCrashlytics
- AppsFlyer / Adjust / Branch / Singular
- Google AdMob / Google-Mobile-Ads-SDK
- Facebook Login / Facebook Core / Facebook Audience Network
- Mixpanel / Amplitude
- OneSignal / Iterable / Braze / CleverTap
- Adobe SDKs
- Bugsnag, Sentry, Instabug
- IronSource, Unity Ads, AppLovin, Vungle, Mintegral, Tapjoy

(The list is updated periodically — always check the Apple page.)

When you adopt one of these SDKs, you inherit its data collection — your app's privacy manifest and App Privacy Details must reflect what the SDK does, even if you don't actively use that data.

### 3.5 What the privacy policy must say (Privacy Manifest mapping)

The privacy policy must:
1. Disclose every category in `NSPrivacyCollectedDataTypes` as a data category in the policy
2. Disclose every third-party SDK that ships its own manifest as a third-party recipient
3. Disclose tracking (if `NSPrivacyTracking` is true) under an "Advertising" or "Tracking" section, including the kinds of identifiers used (IDFA, IDFV, etc.) and how the user can opt out
4. Reflect any data sharing implied by `NSPrivacyTrackingDomains`

The aggregate `PrivacyInfo.xcprivacy` (your app's + every linked SDK's) is what Apple uses to auto-populate the App Privacy Details preview — Xcode 15+ shows this in "Generate Privacy Report".

---

## 4. App Tracking Transparency (ATT)

ATT has been required since iOS 14.5 (April 2021) under Apple's [User Privacy and Data Use policy](https://developer.apple.com/app-store/user-privacy-and-data-use/).

### 4.1 When is ATT permission required

You must request ATT permission via `ATTrackingManager.requestTrackingAuthorization(completionHandler:)` before:
- Accessing `ASIdentifierManager.advertisingIdentifier` (the IDFA)
- Tracking the user across apps and websites owned by other companies (as Apple defines tracking — see § 2.4)
- Sharing data with third parties for cross-app advertising or measurement

If permission is denied or not yet granted, the IDFA returns all zeros and tracking is prohibited (regardless of whether you have another identifier).

### 4.2 NSUserTrackingUsageDescription

You must include `NSUserTrackingUsageDescription` in Info.plist with a string explaining why your app wants to track the user. The string is shown in the ATT system prompt — Apple has rejected apps for misleading text (e.g., promising rewards in exchange for permission, scary "without tracking the app may not work" warnings).

### 4.3 What the privacy policy must say (ATT mapping)

- Disclose **all uses of the IDFA** (and any other identifiers used for cross-app/cross-site tracking)
- Identify the **third parties that receive identifiers**
- Explain the **purpose** (targeted ads, measurement, attribution)
- Explain how the user can **disable tracking** (revoking ATT permission in iOS Settings)
- Explain that **declining tracking does not affect app functionality** (Apple Guideline 5.1.1(ii))

---

## 5. Info.plist purpose strings (`NSXxxUsageDescription`)

Whenever your app requests a sensitive permission, iOS displays a system prompt with text drawn from your Info.plist. These purpose strings are **required** — the app crashes on first invocation if missing. Apple also reviews each one for clarity and accuracy. The privacy policy must align with what the purpose strings claim.

Common purpose strings and the policy disclosures they imply:

| Info.plist key | iOS API | Privacy-policy implication |
|---|---|---|
| `NSLocationWhenInUseUsageDescription` | Foreground location | Disclose location collection (precise vs coarse), purpose, retention |
| `NSLocationAlwaysAndWhenInUseUsageDescription` | Background location | Disclose background location use explicitly, with examples |
| `NSLocationAlwaysUsageDescription` (deprecated iOS 11+) | Background-only legacy | Same |
| `NSLocationTemporaryUsageDescriptionDictionary` | Just-this-once precise location upgrade | Disclose the precise-location use case |
| `NSCameraUsageDescription` | Camera | Disclose camera use, what's done with captured content |
| `NSMicrophoneUsageDescription` | Microphone | Disclose audio capture, processing, retention |
| `NSPhotoLibraryUsageDescription` | Photo library read | Disclose read access, what photos do |
| `NSPhotoLibraryAddUsageDescription` | Photo library add-only | Less invasive; mention "save to library" use |
| `NSContactsUsageDescription` | Contacts | Disclose contacts access; explicitly say if you upload them |
| `NSCalendarsUsageDescription` | Calendars (legacy) | Disclose calendar event read/write |
| `NSCalendarsFullAccessUsageDescription` / `NSCalendarsWriteOnlyAccessUsageDescription` | iOS 17+ split calendar permissions | Same |
| `NSRemindersUsageDescription` (legacy) / `NSRemindersFullAccessUsageDescription` (iOS 17+) | Reminders | Disclose reminders access |
| `NSHealthShareUsageDescription` | Read from HealthKit | Disclose health data read, types, retention; mandatory privacy policy under Guideline 5.1.3 |
| `NSHealthUpdateUsageDescription` | Write to HealthKit | Same |
| `NSHealthClinicalHealthRecordsShareUsageDescription` | Clinical Health Records | Same, plus HIPAA implications if covered |
| `NSMotionUsageDescription` | CoreMotion / pedometer | Disclose motion data use |
| `NSSiriUsageDescription` | SiriKit | Disclose Siri integration, what's shared with Apple |
| `NSSpeechRecognitionUsageDescription` | Speech recognition | Disclose audio sent to Apple for transcription |
| `NSAppleMusicUsageDescription` | Apple Music | Disclose music-library access |
| `NSHomeKitUsageDescription` | HomeKit | Subject to Guideline 5.1.3; no advertising use of HomeKit data |
| `NSBluetoothAlwaysUsageDescription` | Bluetooth | Disclose Bluetooth use, peripherals accessed |
| `NSBluetoothPeripheralUsageDescription` (legacy) | Bluetooth peripheral | Same |
| `NSLocalNetworkUsageDescription` | Local network discovery | Disclose what's discovered, why |
| `NSNearbyInteractionUsageDescription` | UWB / Nearby Interaction | Disclose nearby-device data |
| `NSFaceIDUsageDescription` | Face ID authentication | Disclose Face ID use; note authentication happens on-device |
| `NSUserTrackingUsageDescription` | ATT | See § 4 |
| `NSFocusStatusUsageDescription` | Focus / Notifications status | Disclose use |
| `NSSensorKitUsageDescription` | SensorKit (research apps) | Heavy disclosure required |
| `NSGKFriendListUsageDescription` | Game Center friends | Disclose friend-list access |
| `NSDocumentsFolderUsageDescription`, `NSDesktopFolderUsageDescription`, `NSDownloadsFolderUsageDescription`, `NSRemovableVolumesUsageDescription`, `NSNetworkVolumesUsageDescription` | macOS file-system zones | Disclose access (macOS apps) |

If the user's Info.plist contains one of these keys, the policy MUST disclose the corresponding processing — Apple cross-checks during review.

---

## 6. HealthKit-specific rules (Guideline 5.1.3)

Apps using HealthKit:
- Must have a privacy policy (mandatory; not optional)
- May not use HealthKit data for advertising, marketing, or other use-based data mining beyond improving health/medical/fitness management or for medical research
- May not disclose HealthKit data to third parties for advertising or data mining
- Must request user permission for each data type accessed (read and write separately)
- Should generally process HealthKit data on-device when possible

Suggested clause in the policy:

> *We access health data from Apple Health only with your explicit permission and only for the purpose of [purpose]. We never use Health data for advertising or marketing, and we never share Health data with third parties for their own purposes. You can revoke our access at any time in iOS Settings → Health → Data Access & Devices.*

---

## 7. HomeKit-specific rules (Guideline 5.1.3)

Apps using HomeKit:
- May not use HomeKit data for advertising, marketing, or use-based data mining
- May not use HomeKit data for any purpose other than providing or improving home configuration and automation features
- Must clearly disclose HomeKit use in the privacy policy

---

## 8. Sign in with Apple

Apple requires that apps offering third-party sign-in (Google, Facebook, etc. or first-party with similar function) **must also offer Sign in with Apple** — see Guideline 4.8. Exceptions are limited.

Privacy policy implications:
- Disclose Sign in with Apple as an authentication option
- Disclose what data you receive (typically: a per-app stable unique ID, the user's name if they choose to share it, and the user's email — which may be a per-app private relay address if they choose "Hide My Email")
- Note that the user can revoke the connection at any time in iOS Settings → Apple Account → Sign in with Apple

---

## 9. Apple Push Notification service (APNs), CloudKit, MapKit

These are Apple-provided platform services. Disclose them as Apple infrastructure rather than as third parties — Apple's [Privacy Policy](https://www.apple.com/legal/privacy/) governs Apple's handling. A line like:

> *We use Apple Push Notification service (APNs) to deliver push notifications to your iOS device. Apple's handling of the push tokens it generates is governed by Apple's Privacy Policy.*

---

## 10. TestFlight

TestFlight has its own privacy concerns: Apple shares your TestFlight builds with up to 10,000 external testers and collects build metrics. Disclosure isn't required in the public-facing privacy policy if the app isn't publicly available via TestFlight, but TestFlight builds themselves must still link to your privacy policy.

---

## 11. App Store Connect — what fields must match

When you submit an app:

1. **Privacy Policy URL** (Section App Information → General Information) — must be a public HTTPS URL serving the privacy policy. Required for all apps since 2018.
2. **Privacy Choices URL** (Section App Information → Privacy Choices URL) — optional unless you offer CCPA opt-out. If you do, paste the URL of your "Do Not Sell or Share My Personal Information" page here.
3. **App Privacy Details questionnaire** — the data types, purposes, and tracking classification. MUST match what your privacy policy says.

Apple's review team will compare the policy URL to the questionnaire and reject inconsistencies (a common rejection reason: questionnaire says "no data collected" but the policy mentions Firebase Analytics).

---

## 12. Pre-flight checklist for iOS apps

When the privacy-policy-generator skill finishes generating a policy for an iOS app, include this checklist in the post-flight summary:

- [ ] Host `PRIVACY.md` at a publicly accessible HTTPS URL (e.g., GitHub Pages, your marketing site, Notion public page)
- [ ] Paste the URL into App Store Connect → App Information → Privacy Policy URL
- [ ] Complete the App Privacy Details questionnaire to match the data categories in the policy
- [ ] If you offer CCPA opt-out, configure the Privacy Choices URL in App Store Connect
- [ ] Generate or update `PrivacyInfo.xcprivacy` for the app target and verify each third-party SDK ships its own (Xcode → Product → Generate Privacy Report)
- [ ] Update each `NSXxxUsageDescription` in Info.plist to be specific and accurate; ensure consistency with the policy
- [ ] If using ATT, set `NSUserTrackingUsageDescription` and verify the system prompt copy is non-misleading
- [ ] If using HealthKit, double-check no health data flows to third parties for advertising
- [ ] If in the Kids Category, remove all third-party analytics and advertising SDKs (or use only Apple-approved ones designed for kids)
- [ ] Implement in-app account deletion at a discoverable path (Guideline 5.1.1(v))
- [ ] Implement the in-app privacy-rights flow (export, delete, opt-out toggles)
- [ ] Implement GPC support on the web companion if applicable
- [ ] Have a lawyer review before launch for health/financial/biometric/children's data

---

## Sources

- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)
- [User Privacy and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/)
- [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files)
- [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api)
- [Adding a privacy manifest to your app or third-party SDK](https://developer.apple.com/documentation/bundleresources/adding-a-privacy-manifest-to-your-app-or-third-party-sdk)
- [Account deletion within apps required starting January 31](https://developer.apple.com/news/?id=mdkbobfo) (later extended to June 30, 2022)
- [Apple Privacy Policy](https://www.apple.com/legal/privacy/)

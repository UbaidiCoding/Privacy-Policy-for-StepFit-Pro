# Privacy Policy for StepFit Pro

**Last Updated: May 30, 2026**

This Privacy Policy describes how **StepFit Pro** ("the Application," "we," "us," or "our") collects, uses, stores, and protects your dynamic health, step tracker, and athletic biometric information when you use our mobile application. 

At StepFit Pro, we are committed to complete transparency, ironclad digital privacy, and giving you absolute control over your health data.

---

## 1. Local-First & On-Device Storage Architecture
StepFit Pro is built on a **local-first architecture**. 
- **SQLite Room Database**: All of your entered biometrics (including name, age, height, weight, daily step goals, biological gender, and fitness mode target) are stored directly inside your device's built-in secure SQLite Room database sandbox.
- **No Direct Telemetry Mining**: We do not run background server scripts to farm, scrape, harvest, or aggregate your physical or athletic telemetry for commercial advertising profiles.
- **Permanent Hard Reset Control**: You have a sovereign right to your data. At any time, you can navigate to the **Settings & System** tab within the application and trigger a **Hard Reset**, which instantly and permanently deletes all biometrics, historical logs, achievements, and caching parameters from your local memory.

## 2. Hardware Sensors & Device Connections
To automatically record your performance with maximum hardware precision and minimal battery drain, StepFit Pro requests key device permissions:
- **Activity Recognition Permission (`android.permission.ACTIVITY_RECOGNITION`)**: Utilizes low-power device motion sensors (`TYPE_STEP_DETECTOR` and `TYPE_STEP_COUNTER`) to count steps in real-time.
- **Background Telemetry Syncing**: Our high-fidelity tracking system uses a lightweight foreground background service to process incoming step updates smoothly without losing context or steps.
- **Notifications (`android.permission.POST_NOTIFICATIONS`)**: Used optionally to deliver smart alarms, hydration reminders, and milestone notifications.

No physical sensor data generated from these connections leaves your device without your explicit intent.

## 3. Google Gemini AI Coach Integration
StepFit Pro features an optional **Gemini AI Coach** that synthesizes custom training strategies, hydration insights, and motivational feedback.
- **Data Transmission**: When you interact with the AI Coach on the Training Dashboard, the application compiles a localized summary of your target fitness mode (e.g., *Fat Burn*, *Weight Loss*), current step tally, and recent physical logs to compose a coaching prompt.
- **Zero Identifier Logs**: No personal identifiers (such as custom email accounts or private credentials) are attached to these requests.
- **API Security**: All interactions are processed securely through custom endpoint architectures utilizing the AI Studio Platform with the latest industry-standard encryption protocols.

## 4. Privacy Control & Secure Mode
Within the Profile settings, you can toggle **Privacy Secure Mode**:
- Toggling this active restricts diagnostic telemetry and enforces strict offline-only limits on the app's interfaces to ensure your sensory parameters remain confined to your localized runtime environments.

## 5. Offline Data Export Sovereign Control
StepFit Pro respects your ownership of your data parameters. At any time, you can use the **Export Workout & Fitness Logs** engine in Settings to copy a complete CSV-formatted backup of your steps, distance metrics, and physical activity coordinates directly to your system clipboard for integration with external analysis tools.

## 6. Children's Biometric Records
Because our application is designed to function strictly locally without server accounts, we do not intentionally or knowingly collect, solicit, or maintain personal records from children under the age of 13.

## 7. Compliance Updates
We may update this Privacy Policy to reflect future changes in Android platform permissions, sensor APIs, or local secure storage mechanisms. You are encouraged to review the in-line policy through the "Privacy Control" segment of the Profile tab at your leisure.

---

### Contact & Developer Support
If you have questions regarding our localized cryptographic integrity, the Room schema integrations, or our offline-first commitments, you may contact our development group directly via:
- **Developer Portal Support**: `devsamiubaidi@gmail.com`

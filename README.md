# Diabetes Home Monitoring Record Viewer

**A SMART on FHIR Application for Nursing Review of Home Monitoring Data**

## Overview

The Diabetes Home Monitoring Record Viewer is a SMART on FHIR application designed to help nurses review home monitoring data from patients with diabetes.

The app retrieves patient information and available measurements, including blood glucose, blood pressure, heart rate, body weight, and other vital signs, from a FHIR sandbox.

It also generates a historical blood glucose summary and shows which dates over the past week are missing recorded measurements.

This application is intended for educational demonstration using synthetic patient data.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | Displays patient information, home monitoring records, and a historical blood glucose summary. Completes SMART authorization using `FHIR.oauth2.ready()`. |
| `launch.html` | Starts SMART standalone authorization using `FHIR.oauth2.authorize()`. |
| `health.html` | Checks whether GitHub Pages static hosting is working. |
| `.nojekyll` | Allows GitHub Pages to serve the files without Jekyll processing. |
| `README.md` | Provides launch instructions and explanations of the assignment requirements. |

---

## Launch Instructions

**Application URL:** https://aprilsnow14.github.io/Smart-App-2_copy/

**SMART Launch URL:** https://aprilsnow14.github.io/Smart-App-2_copy/launch.html

**GitHub Repository:** https://github.com/aprilsnow14/Smart-App-2_copy

### Steps to Launch

1. Open the SMART Launch URL.
2. Complete the SMART Health IT R4 sandbox authorization.
3. After authorization, the app displays the patient's available home monitoring records.

*These are the expected GitHub Pages URLs and must be verified after deployment.*

### SMART Configuration

| Setting | Value |
|---|---|
| FHIR Sandbox | SMART Health IT R4 Sandbox |
| Launch Mode | Patient Standalone Launch |
| Client ID | `my_web_app` |
| Redirect URI | `index.html` |
| SMART Library | `fhirclient@3.0.1` |
| Requested Scopes | `launch/patient openid fhirUser patient/Patient.read patient/Observation.read` |

The application uses a patient standalone launch to demonstrate authorized access to synthetic patient data. The clinical use case is nurse-facing, but the current implementation does not authenticate a nurse through an EHR.

### Steps to Launch

1. Open the SMART Launch URL.
2. The application redirects to the SMART Health IT R4 sandbox.
3. Complete the sandbox's patient authorization process.
4. After authorization, the browser returns to `index.html`.
5. The application retrieves the authorized patient's information and available Observation resources.
6. Review the home monitoring records and historical blood glucose summary.

**Expected Result:** The application displays patient information, available home monitoring measurements, and a historical blood glucose summary.

---

## Publish and Verify

1. Upload `index.html`, `launch.html`, `health.html`, `.nojekyll`, and `README.md` to the root of the GitHub repository.
2. Open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**.
4. Choose **main** and **/(root)**.
5. Save the settings.
6. Open `health.html` to verify that static hosting works.
7. Open `launch.html` and complete SMART authorization.
8. Confirm that patient information and available monitoring records are displayed.

The health check confirms static hosting only. It does not verify SMART authorization or FHIR data retrieval.

---

# Assignment Requirements

## Requirement 1: Working App and Clear Purpose

### Intended Users

Nurses caring for patients with diabetes.

### Purpose

To support nursing review of home monitoring measurements shared by patients with diabetes.

### Main Features

**1. Patient Information**

Displays basic patient information, including name and date of birth.

**2. Home Monitoring Records**

Displays available measurements, including:

- Blood glucose
- Blood pressure
- Heart rate
- Body weight
- Body temperature
- Oxygen saturation

Each record includes the measurement value, unit, and date when available.

**3. Historical Blood Glucose Summary**

Identifies:

- Dates without recorded blood glucose measurements.
- Dates with blood glucose measurements outside predefined demonstration thresholds.

### Improvements Beyond the Starter App

The original starter application focused on creating an International Patient Summary and SMART Health Link.

This modified application focuses on nursing review of diabetes home monitoring data.

The main changes include:

1. Reorganizing FHIR Observation data into home monitoring records.
2. Displaying relevant measurements with values, units, and dates.
3. Adding a historical blood glucose summary.
4. Removing International Patient Summary and SMART Health Link functionality.

---

## Requirement 2: FHIR Data Retrieval and Use

The application retrieves data from the SMART Health IT R4 sandbox using SMART-authorized FHIR requests.

### FHIR Resources

| Resource | Purpose |
|---|---|
| `Patient` | Retrieves patient demographic information. |
| `Observation` | Retrieves available blood glucose, vital signs, and body weight measurements. |

### FHIR Requests

The application uses the authorized SMART client to retrieve patient information:

```javascript
const patient = await client.patient.read();
```

It also requests Observation resources associated with the authorized patient:

```javascript
const observations = await client.request(
  "Observation?patient=" +
  encodeURIComponent(client.patient.id) +
  "&_count=100",
  {
    pageLimit: 0,
    flat: true
  }
);
```

The patient ID obtained from the SMART authorization context is used to retrieve observations for the correct patient.

### Data Processing

The application:

1. Retrieves patient information.
2. Retrieves available Observation resources.
3. Identifies relevant measurements using LOINC codes.
4. Extracts measurement values, units, and dates.
5. Sorts records by measurement date.
6. Generates a historical blood glucose summary.

### LOINC Codes

| Measurement | LOINC Code |
|---|---|
| Blood glucose | `2339-0` |
| Systolic blood pressure | `8480-6` |
| Diastolic blood pressure | `8462-4` |
| Heart rate | `8867-4` |
| Body weight | `29463-7` |
| Body temperature | `8310-5` |
| Oxygen saturation | `59408-5` |

The application identifies measurements using these predefined codes. Other codes or data structures may not be recognized.

---

## Requirement 3: SMART on FHIR Workflow and Settings

The application uses the SMART JavaScript client library (`fhirclient@3.0.1`) to complete SMART authorization.

### Launch Type

The application uses **Patient Standalone Launch**.

The launch begins from `launch.html`, which directs the browser to the SMART Health IT R4 sandbox for authorization.

This is an educational simulation of patient-authorized data access. The application is intended to demonstrate a nursing review workflow but does not currently implement EHR-based nurse authentication.

### FHIR Server Base URL (`iss`)

The FHIR server URL is constructed in `launch.html`:

```javascript
var sandboxIss =
  "https://launch.smarthealthit.org/v/r4/sim/"
  + btoa(JSON.stringify(launchOptions))
      .replace(/=+$/g, "")
      .replace(/\+/g, "-")
      .replace(/\//g, "_")
  + "/fhir";
```

The `iss` parameter identifies the FHIR server.

The SMART client uses the server's SMART configuration to discover the authorization and token endpoints.

### Client ID

```javascript
clientId: "my_web_app"
```

The Client ID identifies the application to the authorization server.

It is not a Client Secret or Access Token.

### Scopes

```javascript
scope:
  "launch/patient openid fhirUser " +
  "patient/Patient.read " +
  "patient/Observation.read"
```

| Scope | Purpose |
|---|---|
| `launch/patient` | Requests patient context. |
| `openid` | Requests OpenID Connect authentication. |
| `fhirUser` | Requests information about the authenticated FHIR user. |
| `patient/Patient.read` | Requests permission to read patient information. |
| `patient/Observation.read` | Requests permission to read patient observations. |

The authorization server determines which requested scopes are granted.

### Redirect URI

```javascript
redirectUri: "index.html"
```

After authorization, the browser returns to `index.html`.

The resolved Redirect URI must match the configuration accepted by the authorization server.

### Starting Authorization

In `launch.html`:

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope:
    "launch/patient openid fhirUser " +
    "patient/Patient.read " +
    "patient/Observation.read",
  redirectUri: "index.html",
  iss: sandboxIss
});
```

This function starts the SMART authorization process and redirects the browser to the authorization server.

### Completing Authorization

In `index.html`:

```javascript
FHIR.oauth2.ready()
  .then(loadPatientData)
  .then(showPatientData)
  .catch(function(error) {
    if (cameBackFromAuth) {
      showError(error);
    }
  });
```

After authorization:

1. The authorization server redirects the browser back to the application with an authorization code.
2. The SMART client completes the authorization-code exchange and obtains an access token.
3. `FHIR.oauth2.ready()` provides an authorized FHIR client.
4. The application uses the authorized client to request Patient and Observation resources.

The SMART JavaScript client handles the underlying OAuth exchange.

---

## Requirement 4: Accurate and Understandable Information

The application displays available measurements with their values, units, and dates.

### Historical Blood Glucose Summary

The application identifies:

1. Dates without recorded blood glucose measurements.
2. Dates with measurements outside predefined demonstration thresholds.

The demonstration thresholds are:

- Lower threshold: 70 mg/dL
- Upper threshold: 180 mg/dL

These thresholds are used only for educational demonstration and are not individualized clinical targets.

The application does not distinguish fasting, premeal, or postmeal blood glucose measurements.

### Missing Data

If no relevant monitoring records are available, the application displays:

> No home monitoring records available.

Missing records do not necessarily mean that the patient did not perform the measurements.

### Limitations of Data Interpretation

The application does not provide clinical diagnoses or treatment recommendations.

---

## Requirement 5: Responsible Development

### Synthetic Data

The application uses synthetic patient data from the SMART Health IT R4 sandbox.

No real patient data are intended to be used in this demonstration.

### Secret Protection

The application uses a public Client ID and does not require a Client Secret in the source code.

Access tokens are handled by the SMART JavaScript client and are not intentionally included in the public repository.

Passwords, access tokens, and other sensitive credentials should not be included in submitted materials.

### Application Limitations

- The application displays only data available from the connected FHIR server.
- The sandbox may not contain daily home monitoring measurements.
- Missing records do not necessarily mean measurements were not performed.
- The application does not support direct patient data entry.
- The application does not integrate directly with home monitoring devices.
- The historical blood glucose summary uses predefined demonstration thresholds.
- The application does not provide automated clinical alerts, diagnoses, or treatment recommendations.
- The current launch demonstrates patient-authorized access rather than a production nursing EHR workflow.

---

## Requirement 6: Kill the Clipboard

**Not applicable.**

This application is designed for nursing review of home monitoring records.

It does not implement patient-facing IPS sharing, SMART Health Links, or QR-based health information sharing.

---

## Demonstration Video

**YouTube Link:** [Insert URL after recording]

The demonstration video will cover:

1. Working application and purpose.
2. FHIR data retrieval and use.
3. SMART authorization workflow and settings.
4. Accurate information presentation.
5. Responsible development.

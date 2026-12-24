# My Medicine Check

A patient-facing SMART on FHIR app that helps patients keep track of their medicines safely by showing their current medications and recorded allergies in one view. Patients can also share the summary with a clinic using a QR code. It runs on GitHub Pages and uses the SMART Health IT R4 sandbox, which contains **synthetic (made-up) patients only**.

- **App (start here):** https://javeriamoazzam.github.io/Smart-App/launch.html
- **Repository:** https://github.com/JaveriaMoazzam/Smart-App

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://javeriamoazzam.github.io/Smart-App/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). You do not need to set up the launcher. `launch.html` already has the settings. |
| Launch mode | Patient standalone launch |
| Settings to enter | None |

1. Open the first URL above. The page says "Starting patient sign-in…" and moves to the sandbox.
2. On the **Patient Login** page, choose **Mr. Adolfo Marquardt** and select **Login**. The list has two sample patients. Leave the password as it is. This is a demo user, not a real account.
3. On the **Authorize App Launch** page, select **Approve**.
4. The browser returns to the app. **Success:** the page titled **My Medicine Check** shows the patient's name with **My medicines** and **My allergies** below it.
5. Try the main feature: tick **Show active medicines only**. The stopped medicines disappear and only the active one stays.
6. Under **Share with a clinic**, select **Create health link**. Scan the QR code with a phone, or open the link in the box, to see what a clinic would see.

To see a record with no allergies, sign out, sign in again and choose **Mr. Abdul Koepp**.

If sign-in shows an error, close the tab and start again from step 1.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who take one or more medicines.

**Problem:** at an appointment, patients are often asked to remember every medicine and allergy. It is easy to forget one, or to list a medicine that was already stopped.

**What the user can do:**

- See their medicines, with the active ones first and a label showing the status of each one.
- Tick a box to show active medicines only.
- See recorded allergies with the type, risk level and reaction when the record has them.
- See health problems, vaccines and recent results.
- Create a QR code to share the summary with a clinic.

**What I changed from the starter app:** the starter showed plain lists of names. I added the medicine status labels, active medicines first, the active-only filter, allergy details, readable dates, blood pressure values, newest results first, and messages for missing or unavailable information. I also changed the layout so medicines and allergies come first. The sign-in code and the health link code came from the course starter.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT, FHIR R4. All requests are GET requests made in `loadSummary()` and `search()` in `index.html`.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `Patient/{id}` | Name, birth date, age and gender at the top |
| MedicationRequest | `MedicationRequest?patient={id}&_count=20` | My medicines: name, dose, date prescribed and status |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | My allergies: name, type, risk level, reaction and status |
| Condition | `Condition?patient={id}&_count=20` | Health problems |
| Immunization | `Immunization?patient={id}&_count=20` | Vaccines |
| Observation | `Observation?patient={id}&_count=20&_sort=-date` | Recent results, newest first |

**How they relate:** each clinical resource points back to one Patient. The app gets the patient ID from the sign-in (`client.patient.id`) and uses it in every search, so all the lists belong to the same person. The server returns a Bundle, and the app reads the resources inside it.

## Requirement 3: SMART workflow and settings

The app uses the [fhirclient.js](https://docs.smarthealthit.org/client-js/) library, version 3.0.1.

| Setting | In this app |
| --- | --- |
| Launch type | **Patient standalone launch.** The user starts from `launch.html`, not from inside an EHR. The number `3` in `launchOptions` tells the sandbox to use this type. The two patient IDs after it limit the login list to two sample patients. The patient context comes from the login, because the app asks for `launch/patient`. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{settings}/fhir`, built in the `sandboxIss` variable. The library reads `.well-known/smart-configuration` under this address to find the authorization and token URLs. |
| Client ID | `my_web_app`. It tells the server which app is asking. It is public. It is not a client secret, which would be a private password for the app, and it is not an access token, which is the temporary key given after sign-in. This app has no client secret. |
| Scopes | See the table below. |
| Redirect URI | `index.html`, which becomes `https://javeriamoazzam.github.io/Smart-App/index.html`. The browser returns here after approval. On a real server it must match the registered URL exactly, so the code is not sent to a different site. |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html`. It finds the server's settings and sends the browser to the authorization page. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html`. It exchanges the authorization code for an access token and gives the app a `client` that can make FHIR requests. |

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks the sandbox to tell the app which patient signed in |
| `openid fhirUser` | Identifies the user who signed in |
| `patient/Patient.read` | Name, birth date and gender |
| `patient/MedicationRequest.read` | Medicines |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/Condition.read` | Health problems |
| `patient/Immunization.read` | Vaccines |
| `patient/Observation.read` | Recent results |

All the `patient/` scopes are read-only and only cover the signed-in patient. The server can grant fewer scopes than the app asks for. If a section is not allowed, the app says that part of the record could not be loaded.

**What happens, in order:**

1. `launch.html` calls `authorize()` and the browser goes to the sandbox.
2. The patient logs in and approves the scopes.
3. The sandbox sends the browser back to `index.html` with a short-lived authorization code in the URL.
4. `ready()` sends that code to the token URL and receives an access token and the patient ID. The library also uses PKCE: it sends a one-time secret made at the start of sign-in, so a stolen code cannot be used by someone else.
5. The library adds the access token to each FHIR request, and the app shows the results.

## Requirement 4: Accurate and understandable information

- Dates are written out, such as "August 2, 1949", and each medicine shows its status.
- An empty allergy list says "No allergy records were found. This does not mean you have no allergies." The medicine list has a similar message.
- If a request fails, that section says it could not be loaded, so an error does not look like an empty record.
- If the server has more than 20 records of one type, the app says that only the first 20 are loaded.
- Missing personal details show as "not recorded".
- The app shows what is in the record. It cannot tell if the patient really takes a medicine.

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox. No real patient information is used, and none should be entered.
- **Secret protection:** there are no passwords, tokens or client secrets in this repository. The access token is kept in the browser tab's session storage and is cleared by **Sign out**. Token values are not shown in the recording.
- **Limitations:**
  - It is a learning demo and not for real medical care.
  - It is read-only. Patients cannot add or correct a medicine.
  - It does not check for interactions between medicines, or between medicines and allergies.
  - It loads up to 20 records of each type.
  - Anyone with the QR code can open the shared summary. The link has no passcode or end date.

## Requirement 6: "Kill the Clipboard" feature

This applies because the app is for patients and can share their summary.

- **What it shares:** the patient's details, problems, allergies, medicines, vaccines and results, as an [International Patient Summary](https://hl7.org/fhir/uv/ips/) (IPS).
- **How it works:** `ipsBundle()` puts the records into one IPS document. `createHealthLink()` encrypts it in the browser, uploads the encrypted file to the public demo server `api.vaxx.link`, and makes a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) and QR code. The key to unlock the file is in the link, not on the server.
- **What the clinic sees:** scanning the code opens the summary in a [viewer](https://viewer.tcpdev.org/).
- **How it helps:** the patient does not have to write the same medicines and allergies on a paper form at every visit.
- **Works now:** creating the link and QR code, and opening it in the viewer.
- **Planned:** a passcode, an end date, and letting the patient choose what to share.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the patient sign-in |
| `index.html` | The app. The sandbox returns here after sign-in. |
| `health.html` | Checks that the site is online |
| `images/` | Background pattern |
| `prompts/` | AI prompt from the course |

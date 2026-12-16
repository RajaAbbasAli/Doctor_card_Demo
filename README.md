# Doctor Smart Card (Demo)

A simple digital card for doctors and private clinics. A patient scans one QR code or opens one link, and gets everything they need on their phone: timings, fees, location, appointment booking and emergency numbers.

No app to install. No login. It works in any phone browser.

**Live demo:** https://YOUR-USERNAME.github.io/doctor-card-demo/

| Opening screen | Options | Booking |
|---|---|---|
| ![Opening](screenshots/opening.png) | ![Options](screenshots/options.png) | ![Booking](screenshots/booking.png) |

> All names, fees, addresses and payment numbers in this demo are **samples**. Your clinic's real details replace them.

---

## How a patient uses it (real-life examples)

**1. A new patient finds the clinic**
A QR code is printed on the clinic door, the visiting card or a banner. The patient scans it and sees the doctor, the services, the address and today's timings. No need to call and ask.

**2. A patient wants an appointment**
The patient taps **Book an Appointment**, types a name, picks a day and a time, and taps one button. WhatsApp opens with the message already written. The clinic only has to reply "Confirmed".

**3. A patient is not sure if the clinic is open**
At the top of the card, a live sign says **Open now** or **Closed · Opens tomorrow 4:00 PM**. The patient does not have to call.

**4. A patient is coming from far away**
The patient taps **Directions** to open the map, or **Call** to ask the way. Good for patients who travel from villages and other towns.

**5. A patient wants to pay the fee**
The patient taps **Pay Fee**, copies the JazzCash, EasyPaisa or bank number, and sends the payment screenshot on WhatsApp.

**6. Something urgent happens**
The **Emergency** option shows Rescue 1122 and Edhi 115 with one-tap call buttons, and tells the patient not to wait for an appointment.

**7. A happy patient wants to say thanks**
The patient taps **Leave a Review** and writes a Google review. More reviews help new patients trust the clinic.

**8. A patient tells a family member**
The patient taps **Share & Save** to send the link or save the doctor's contact in the phone.

---

## What is inside the card

- Live Open / Closed sign (based on the clinic timings)
- Appointment request on WhatsApp (day, time, reason)
- Timings and fees
- Address, map and call buttons
- Services list
- About the doctor
- Common questions (FAQ)
- Emergency numbers
- Fee payment details
- Google review button
- QR code of the card, and Save Contact
- Works on small phones and big screens

## Extra features that can be added

More features can be added to match your clinic's needs:

- Urdu and other local languages
- Many doctors or many branches in one card
- Automatic WhatsApp reminders before the appointment
- An online booking calendar that shows only free slots
- WhatsApp auto-replies for timing, fee and location questions
- A QR code on the prescription slip with simple care tips
- Your own payment QR codes
- Your clinic's logo and colours, and a print-ready card with QR

---

## How to put it online (free, about 5 minutes)

1. Create a **public** repository on GitHub, for example `doctor-card-demo`.
2. Upload `index.html` (and the `screenshots` folder if you want pictures in this page).
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After 1–2 minutes your link is ready: `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`
6. Open the link, go to **Share & Save**, and save the QR image. Print it for the clinic.

## How to change the details for a real clinic

Open `index.html` in any text editor and use "Find" (Ctrl + F). Change these:

| What to change | What to search for |
|---|---|
| Doctor name | `Dr. Sample Name` |
| Clinic name | `Sample Care Clinic` |
| Speciality and degree | `General Physician` and `MBBS` |
| WhatsApp number (for booking) | `923481083252` (format: 92 + number without the first 0) |
| Phone number shown | `0348 1083252` and `tel:+923481083252` |
| Opening hours | `SCHED` (hours use the 24-hour clock, 16 means 4 PM) |
| Fees | `PKR 1,500` and `PKR 800` |
| Address | `Main Bazaar` |
| Services | the `p-services` section |
| Payment numbers | the `p-pay` section |

After editing, upload the file again and wait 1–2 minutes.

## Good to know

- Everything is inside one file, so it loads fast, even on a slow connection.
- The card does **not** store any patient data. The booking form only opens a WhatsApp message.
- Please do not put private medical details on the card. Share those with the doctor in person.
- The card gives information only. It does not give medical advice.

## Want this for your clinic?

Message me on WhatsApp: https://wa.me/923481083252

**Raja Abbas Ali** · AI Automation & Digital Solutions · Skardu, Gilgit-Baltistan, Pakistan

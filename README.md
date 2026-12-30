# Διαιτολογικό Γραφείο Δήμητρας Καραφυλλάκη

Ιστοσελίδα για τη Διαιτολόγο-Διατροφολόγο MSc Δήμητρα Καραφυλλάκη (Θεσσαλονίκη). Υλοποιημένη με καθαρό HTML, CSS και JavaScript (χωρίς build step) και ένα Vercel serverless function (`api/appointment.js`) για αιτήματα ραντεβού. Κάθε push στο `main` γίνεται deploy στο Vercel.

Live: [dimitra-karafyllaki.vercel.app](https://dimitra-karafyllaki.vercel.app)

## Κατάσταση περιεχομένου

- Τα στοιχεία επικοινωνίας, το ωράριο και οι πέντε αξιολογήσεις προέρχονται από την καταχώρηση στο Google Maps (Οκτώβριος 2026).
- Εκκρεμότητες (σημειωμένες με `TODO` στο `index.html`): φωτογραφία (`.about-photo`) και βιογραφικό (`#gnorimia`).
- Τα κείμενα υπηρεσιών, τα πεδία και οι συχνές ερωτήσεις χρειάζονται επιβεβαίωση από τη διαιτολόγο.
- Το ωράριο λειτουργίας υπάρχει σε δύο σημεία: στον πίνακα του `index.html` και στο αντικείμενο `HOURS` του `main.js`.

## Φόρμα ραντεβού

Η φόρμα παραμένει κρυφή μέχρι να ρυθμιστεί η αποστολή email μέσω Resend. Στο Vercel (Settings -> Environment Variables) απαιτούνται:

- `RESEND_API_KEY`: API key από το resend.com
- `APPOINTMENT_TO`: το email του γραφείου που λαμβάνει τα αιτήματα
- `APPOINTMENT_FROM`: αποστολέας σε επαληθευμένο domain στο Resend (π.χ. `Ιστοσελίδα <rantevou@example.gr>`)

Χωρίς αυτά, το `GET /api/appointment` επιστρέφει `{"enabled":false}` και η σελίδα εμφανίζει μόνο την επιλογή τηλεφωνικής κλήσης. Το endpoint δεν αποθηκεύει δεδομένα σε βάση και εφαρμόζει per-instance rate limiting (3 αιτήματα ανά IP ανά 10 λεπτά).

## Ιδιωτικότητα

Οι γραμματοσειρές φιλοξενούνται τοπικά (`assets/fonts`). Δεν χρησιμοποιούνται cookies ή analytics.

## Τοπική προεπισκόπηση

```bash
python3 -m http.server 8765
```

Για να λειτουργήσει και το `/api/appointment` τοπικά, χρησιμοποιήστε `vercel dev`.

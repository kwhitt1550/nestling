# Nestling

A private baby logbook: feeds (breastfeeding timer, bottles, pumping timer, solids), sleep, diapers, temperature, medicine, symptoms, growth, health records and CDC/AAP milestones.

- Static web app hosted on GitHub Pages. Add it to your phone's home screen to use it like an app.
- Data lives in a Firebase Firestore database on the free Spark plan. Nothing about the baby is stored in this repository.
- Only Google accounts on the family list (`config/access` in Firestore) can read or write. See `firestore.rules`.

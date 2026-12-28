# rashed-admin

The staff page for Rashed Group bookings. Static HTML, no build step.

Security does not live here: Firestore rules allow booking creation from the app,
and reading or answering only for a signed-in user with a document in `/staff`.
This file being public gives nothing away.

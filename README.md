# cari-kubur
A web app that helps families find the grave of a loved one in a cemetery. Search a name, see the grave highlighted on a cemetery map, and get GPS directions to it.  Built as a prototype for a Malaysian tanah perkuburan, where graves are often scattered and unmarked, and families can spend a long time looking for one.

**Live demo:** https://cari-kubur.netlify.app/ 

> **Note:** This is a prototype. All names, dates and GPS coordinates in the sample data are made up.

---

## Features

**For visitors**
- Search by name with forgiving matching. It ignores *bin / binti / bte* and treats *Abd.* and *Abdul* as the same, and partial names work.
- A cemetery map with a main road, side path, gate and prayer shelter, and graves scattered in clusters like a real cemetery.
- Tap a grave to see the name, date of birth, date of death and location (section and plot number).
- "Get directions" opens the grave's GPS pin in Google Maps.
- Malay by default, with an EN / BM toggle that remembers your choice.
- Works on phones. No login needed to search.

**For staff**
- Sign in with email and password (Firebase Authentication).
- Add a grave by tapping its position on a map picture, then entering name, dates and an optional plot number.
- Capture the GPS location by pressing one button while standing at the grave. The coordinates are saved but never shown as text.
- Edit or delete existing records.
- Duplicate protection: the same plot number can't be used twice in the same section.
- One-tap import of 80 sample graves to fill an empty database.

## Tech stack

| Part | Technology |
| --- | --- |
| Front end | HTML, CSS and vanilla JavaScript in a single `index.html`, with no build step or framework |
| Database | Cloud Firestore |
| Staff login | Firebase Authentication (Email/Password) |
| Security | Firestore security rules (`firestore.rules`) |
| Hosting | Any static host, such as Netlify or Firebase Hosting |

## Project structure

```
.
├── index.html        # the whole app (UI, map, search, staff tools)
├── firestore.rules   # database security rules
└── README.md
```

## Data model

Each grave is one document in the `graves` collection.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Document ID |
| `name` | string | Full name |
| `born` | string | Date of birth (`YYYY-MM-DD`, optional) |
| `died` | string | Date of death (`YYYY-MM-DD`) |
| `plot` | string | Plot number (optional) |
| `x`, `y` | number | Position on the map, as a percentage (0 to 100) |
| `lat`, `lng` | number | GPS location (optional) |

The section (A to D) is worked out from the grave's position relative to the road.


## Limitations and ideas for next steps

- The map is an illustrated layout, not a real survey. Calibrating it to real GPS corners would let a phone's blue dot show where you are on the map.
- Staff accounts are managed in the Firebase console. An admin page could manage them.
- Bulk import from a CSV of existing cemetery records.
- Per-staff audit history (who added or changed a record).
- Photos of headstones, if families agree.

## License

Add a license of your choice (for example MIT) before publishing.

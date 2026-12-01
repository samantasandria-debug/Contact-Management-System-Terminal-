# Contact Management System - Terminal Version (No GUI)

## 1. Back option
Type `back` at **any** prompt (menu or input field) to go one step back.
Every sub-menu also has `0. Back`.
- Inside a form (Add / Update / Import ...): `back` cancels it, nothing is saved.
- Inside a sub-menu: `back` returns to the Home page.
- On the Home page: `back` logs out to the Welcome screen.

## 2. Comparison with a real-life app (Google Contacts / phone Contacts app)

| Real-life feature (Google Contacts)      | In our project                         | Status |
|------------------------------------------|----------------------------------------|--------|
| Create / view / edit / delete contact    | Add / View / Update / Delete           | Had before |
| Search contacts                          | Search (now also email, address, notes)| Improved |
| Labels (Family, Work ...)                | Category                               | Had before |
| Favorites (star)                         | Favorites menu + `*` in the table      | **Added** |
| Birthday field                           | Birthday (dd-MM-yyyy) + validation     | **Added** |
| Notes field                              | Notes                                  | **Added** |
| Upcoming birthday reminder               | Tools > Upcoming birthdays (30 days)   | **Added** |
| Sort contacts                            | A-Z, Z-A, newest, oldest               | **Added** |
| Trash (restore deleted contacts)         | Delete moves to Trash; Restore / Delete forever / Empty trash | **Added** |
| Import / Export (CSV)                    | Tools > Export / Import CSV            | **Added** |
| Merge & fix (find duplicates)            | Tools > Find duplicate contacts + warning when adding same name | **Added** |
| Contact summary                          | Tools > Statistics                     | **Added** |
| Account settings (change password)       | My Profile > Change password           | **Added** |
| Locked folder / private contacts         | Locked Contacts menu (login password needed); locked contacts hidden from view, search, update, delete, export | **Added** |

## 3. Notes
- Old contact files (8 fields) still load; new files use 11 fields.
- Update screen: press Enter to keep a value, type `-` to clear an optional field.
- CSV export file is created next to the program: `contacts_export_<phone>.csv`.
- Data folder: `data/` (users, contacts, trash).

## 4. Run
```
javac *.java
java Main
```

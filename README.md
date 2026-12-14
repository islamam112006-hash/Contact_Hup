# ContactHub

A contact manager that runs entirely in the browser. Contacts are kept in `localStorage`, so there is no backend and no database.

**Live demo:** https://islamam112006-hash.github.io/Contact_Hup/

## Features

- Add, edit and delete contacts from a modal form
- Each contact has a name, phone, email, address, group and notes, plus an optional photo
- Egyptian mobile numbers are validated as you type and again on save (`010`, `011`, `012`, `015` followed by 8 digits)
- Separate tabs for all contacts, favourites and an emergency list, each with its own empty state
- Live search across name, phone and email, with a running contact count
- Coloured initials avatars for contacts without a photo
- SweetAlert2 popups for validation errors and delete confirmation

## Tech

- HTML, CSS and vanilla JavaScript, no framework
- Bootstrap 5 for the layout, modals and tabs
- Font Awesome icons

## Run it

Open `index.html` in a browser, or use the live demo above.

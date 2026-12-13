# La Réserve and Nœux Environnement websites

Two French websites for the association Nœux Environnement and its venue La Réserve, with a shared admin area, a block-based CMS and room booking, built in PHP and MySQL.

**Status:** school team project, 12 commits between 5 February and 29 March 2026. The last commit is labelled as the final version. The repository does not show whether the sites were deployed for the association.

**Team project:** four students at IG2I (Centrale Lille), school year 2025-2026. The interface is in French because the sites are written for the association's public.

## What it does

**Public sites** (`public/noeux`, `public/reserve`)
- Nœux Environnement: 14 pages (home, actions, market gardening, education, insertion, partners, join us, contact, legal notice and more).
- La Réserve: 11 pages, including an agenda, a room booking form and a contact page.
- Page text, links and images come from CMS blocks in the database. The template text is used as a fallback.
- Contact forms: CSRF token, message saved in `messages_contact`, email to the association. La Réserve's form also has a hidden honeypot field.
- Room booking: choose a room, a date and one or more time slots. Slots already confirmed are disabled, checked again on submit, and staff receive an email.
- Agenda: FullCalendar fed by the association's public Nextcloud calendar (ICS) through a small PHP proxy.
- Map: Leaflet with OpenStreetMap tiles on both contact pages.

**Admin area** (`public/admin`, login required)
- Four roles: administrator > editor > reader > user. Admin pages check the role with `Auth::requireRole()`, directly or through the admin header.
- CMS: create pages, add text, image or link blocks, reorder them by drag and drop (SortableJS), edit text in TinyMCE. An editor's changes are saved as proposals; an administrator publishes them from a validation queue.
- Media library: upload (5 MB maximum, JPEG, PNG or WebP), delete, and import the images already in the site folders.
- Rooms: booking requests by status (pending, confirmed, refused), rooms, time slots, and the slots each room offers.
- Site settings (phone, email and others) stored per site and read with `Services\Parametre::get()`.
- Users: list, search, create, edit role, deactivate, delete (administrators only).
- Password reset by email: random token stored as a SHA-256 hash, valid 30 minutes, usable once.

## How it is built

- PHP without framework or Composer, MySQL through PDO. Plain HTML, CSS and JavaScript, with libraries from CDNs (TinyMCE 6, SortableJS, FullCalendar 6, ical.js, Leaflet).
- `config/bootstrap.php` loads `.env`, sets the session cookie flags (HttpOnly, SameSite=Strict, strict mode, Secure under HTTPS), registers an autoloader for `src/` and loads the PDO connection (`config/db.php`, one shared instance, native prepared statements).
- `src/` holds the shared classes: `Auth` (login, roles), `Csrf`, `Services\Mailer`, `Services\Parametre`, `Services\Uploader`.
- Each public site is a front controller: `index.php?view=page` includes the header, the page template and the footer.
- The admin area has one PHP file per action.
- Security in the code: `password_verify()` on bcrypt hashes and a new session id after login, CSRF tokens compared with `hash_equals()`, prepared statements for login, users, CMS, media, settings and password reset, upload checks on size, extension and real MIME type (`finfo`) with a random file name.
- Size: 94 PHP files, about 10,700 lines (7,800 without the helper libraries copied into each `libs/` folder).

**Data model** (13 tables, `sql/pinf_syra.sql`)

| Table | Role |
|---|---|
| `sites` | the two sites |
| `pages` | CMS pages: URL key, published and proposed title, status |
| `blocs_page` | blocks of a page (text, image, link, iframe, HTML), published and proposed versions |
| `medias` | uploaded or imported images |
| `parametres` | settings per site (contact details and others) |
| `utilisateurs` | admin accounts: email, bcrypt hash, role, active flag |
| `reinitialisations_mdp` | password reset tokens (hash, expiry, date used) |
| `messages_contact` | messages sent through the contact forms |
| `salles` | rooms that can be booked |
| `creneaux` | time slots |
| `disponibilites_salles` | which slots each room offers |
| `reservations` | booking requests and their status |
| `modules` | on/off keys per site, not read by the code yet |

## Run it locally

Requirements: PHP with the `pdo_mysql`, `fileinfo` and `curl` extensions, and MySQL (MAMP, WAMP, XAMPP or a local install). The dump was exported from MySQL 8.0 with PHP 8.3.

1. Create a database and import the dump (or use the Import tab of phpMyAdmin):
   ```bash
   mysql -u root -p -e "CREATE DATABASE pinf_syra CHARACTER SET utf8mb4"
   mysql -u root -p pinf_syra < sql/pinf_syra.sql
   ```
2. Copy the example settings, then set `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASS`:
   ```bash
   cp .env.exemple .env
   ```
   With `APP_ENV=local` and no `SMTP_HOST`, emails are written to `storage/mails.log` instead of being sent.
3. Serve `public/` as the web root (some redirects use absolute paths such as `/login.php`):
   ```bash
   php -S localhost:8000 -t public
   ```
4. Open http://localhost:8000. The start page links to both sites and to the login page.

Demo accounts (administrator, editor, reader) are included in the dump. `php config/seed_users.php` creates them again if they are missing; their login details are in that file. They are for local testing only.

## Repository layout

```
config/           bootstrap.php, db.php, seed_users.php (demo accounts)
src/              Auth.php, Csrf.php, Services/ (Mailer, Parametre, Uploader)
includes/         minimal shared header and footer
sql/              pinf_syra.sql: schema and site content
public/           web root
  index.php       local start page
  login.php       plus logout, forgotten password and reset pages
  noeux/          Nœux Environnement site: index.php, templates/, libs/, css/, assets/
  reserve/        La Réserve site, plus controleur.php (booking), get_occupations.php, api/
  admin/          cms/, medias/, salles/, parametres/, utilisateurs/
  shared/         config.js (admin link used by the start page)
.env.exemple      settings to copy into .env
```

## Limits and next steps

- The booking module (`public/reserve`, `public/admin/salles`) still builds SQL by string concatenation with `addslashes()`. It should move to prepared statements like the rest of the code.
- Booking admin actions have no CSRF token, and room images skip the checks used by the media library.
- `?view=` is checked with `file_exists()` only, not against a list of allowed pages.
- The SQL dump is behind the code: the `blocs_page.style` column is added at runtime by the CMS editor.
- The two sites store about 29 MB of identical images and PDFs twice, and some photos could be compressed.
- No automated tests and no deployment configuration.

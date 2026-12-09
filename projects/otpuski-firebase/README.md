# График на отпуските – Firebase version

The vacation schedule app, now online with Google Firebase (free **Spark** plan):

- Works in **any browser** (Chrome, Edge, Firefox, Safari, phones) – no save pop-ups, no files to replace.
- **One shared database** for everyone; changes appear on all screens within a second.
- **Login** with e-mail and password, with three roles (see below). Users are managed from inside the app.
- **Automatic daily backups**, plus download / restore from the app.

No server to run, no payment card needed.

## Roles

| | Admin | Editor | Viewer |
|---|---|---|---|
| View the schedule, print, export | ✅ | ✅ | ✅ |
| Add / edit / delete leaves | everyone's | **only their own** | ❌ |
| Employees (add, edit, deactivate, allowance days) | ✅ | ❌ | ❌ |
| Settings: company, holidays, positions & colours | ✅ | ❌ | ❌ |
| Users: add, change role, remove, send password link | ✅ | ❌ | ❌ |
| Backups, restore, import | ✅ | ❌ | ❌ |

An **editor** is linked to one employee in the schedule (e.g. `ivo@firma.bg` → Иво Петров) and can only change that employee's leaves.
These permissions are enforced by Google's security rules (`firestore.rules`), not only hidden in the app.

---

## What's in this folder

| File | What it is |
|---|---|
| `public/index.html` | The app |
| `public/firebase-config.js` | Your Firebase project settings (you fill this in – step 4) |
| `firestore.rules` | Security rules: who may read and change data (step 3) |
| `firebase.json` | Settings for publishing with Firebase Hosting (step 5) |

---

## One-time setup (about 20 minutes)

### 1. Create the Firebase project
1. Go to **https://console.firebase.google.com** and sign in with a Google account (preferably a company account that will stay with the firm).
2. Click **Create a project** (or **Add project**), name it e.g. `otpuski`.
3. Google Analytics is not needed – you can switch it off. Click **Create project**.
4. The project starts on the free **Spark** plan. Do not upgrade.

### 2. Turn on e-mail login and add the users
1. In the left menu: **Build → Authentication → Get started**.
2. Tab **Sign-in method** → **Email/Password** → switch on the first toggle (Email/Password) → **Save**.
3. Tab **Users** → **Add user** → enter **your own** e-mail and a password. This is the first admin.
   Colleagues are added later from inside the app (step 7). You don't need to add them here.

### 3. Create the database and protect it
1. Left menu: **Build → Firestore Database → Create database**.
2. If asked for an edition, choose **Standard edition**.
3. **Location:** choose one in **Europe** (e.g. `eur3 (europe-west)` or `europe-west3 (Frankfurt)`). This can't be changed later.
4. Choose **Start in production mode** → **Create**.
5. Open the **Rules** tab, delete everything there, paste the whole content of **`firestore.rules`**, and click **Publish**.
6. Make yourself the admin. Tab **Data** → **Start collection**:
   - Collection ID: `otpuski_users` → **Next**
   - Document ID: **your e-mail in lowercase** (exactly as in step 2.3), e.g. `zahari@firma.bg`
   - Add field: name `role`, type **string**, value `admin`
   - **Save**

   That's the only user you create in the console. Everyone else is added from the app.

### 4. Connect the app to your project
1. Click the ⚙ gear (top left) → **Project settings** → tab **General**.
2. Under **Your apps**, click the **Web** icon `</>`. App nickname: `otpuski`. (You don't need to tick "Firebase Hosting" here.) → **Register app**.
3. Firebase shows code with `const firebaseConfig = { apiKey: "...", authDomain: "...", ... }`.
4. Open **`public/firebase-config.js`** in Notepad and replace each `PASTE_...` value with the matching value from that screen. Save.

These values are not secret. They only identify the project, and the data is protected by the login and the rules.

### 5. Put the app online
Choose **one** option.

**Option A – Firebase Hosting (free, address like `https://otpuski-xxxx.web.app`)**
1. Install **Node.js** (LTS version) from https://nodejs.org.
2. Open **Command Prompt** in this folder (the one with `firebase.json`). In File Explorer: click the address bar, type `cmd`, press Enter.
3. Run these commands one by one:
   ```
   npm install -g firebase-tools
   firebase login
   firebase deploy --only hosting --project YOUR-PROJECT-ID
   ```
   `YOUR-PROJECT-ID` is the `projectId` value from step 4.
4. At the end it prints **Hosting URL** – that's the app's address. Share it with your colleagues.

**Option B – Your Hostinger site**
1. In Hostinger **File Manager**, create a folder inside `public_html`, e.g. `otpuski`.
2. Upload the two files from `public/`: `index.html` and `firebase-config.js`.
3. In Firebase: **Authentication → Settings → Authorized domains → Add domain** → enter your domain (e.g. `firma.bg`).
4. The app is at `https://firma.bg/otpuski/`.

Always open the app from its **web address**. Opening `index.html` straight from your disk isn't a supported setup.

### 6. First login and moving your data
1. Open the app's address and log in with **your editor e-mail**.
2. You'll see **„Първоначална настройка“** (first-time setup).
3. Click **„Импорт от otpuski-db.json / .js“** and choose your current database file from the previous version: `otpuski-db.json` or `otpuski-db.js`.
   Or click **„Започни с празна база“** to start empty.
4. Done. Now add your colleagues (step 7).

### 7. Add your colleagues (in the app)
Open the **„Потребители“** (Users) tab, which only admins see → **„+ Потребител“**:
- **Имейл:** their e-mail.
- **Роля:** Администратор (admin), Редактор (editor) or Само преглед (viewer).
- **Служител:** for an editor, choose their name in the schedule. They'll only be able to change that person's leaves.
- **Начална парола:** leave it empty and they get an e-mail from Google with a link to set their own password. Or type a starting password (at least 6 characters) and tell it to them.

The e-mail from Google may land in spam the first time. You can resend it with **„Линк за парола“**.

---

## Everyday tasks

**Add a colleague:** „Потребители“ → „+ Потребител“ (see step 7).

**Change someone's role or linked employee:** „Потребители“ → „Редакция“.

**Remove a colleague:** „Потребители“ → „Премахни“. They lose access immediately. Their login account still exists but can't see anything. To delete it completely: Firebase console → Authentication → Users → ⋮ → Delete account.
The app won't let you remove yourself or the last admin.

**Forgotten password:** on the login screen enter the e-mail and click **„Забравена парола?“**, or an admin clicks **„Линк за парола“** next to the person in „Потребители“. Google sends a reset link.

**Backups:** the app keeps a copy of the data before the first change of each day.
Admins: **Настройки → База данни → „Архивни копия…“** to download or restore one. Restoring also backs up the current state first.
Now and then, click **„Изтегли копие (JSON)“** and keep the file somewhere safe as an offline copy.

**Updating the app later:** replace `public/index.html` and publish again: Option A, run `firebase deploy --only hosting --project YOUR-PROJECT-ID`; Option B, upload it again. Your data and `firebase-config.js` stay as they are.

---

## Troubleshooting

| Message in the app | What to do |
|---|---|
| „Приложението още не е свързано с Firebase“ | `firebase-config.js` still has `PASTE_...` values. Do step 4. |
| „Нямате достъп“ | The person isn't in „Потребители“. For the very first admin: the document in `otpuski_users` must be named exactly like the e-mail, in lowercase, with `role` = `admin` (step 3.6). |
| „Входът с имейл и парола не е включен“ | Step 2.2 – enable Email/Password. |
| „Грешен имейл или парола“ | Wrong password, or the user isn't in Authentication → Users. |
| „Нямате права за тази операция“ when saving | The person's role doesn't allow it (e.g. an editor changing someone else's leave), or the rules weren't published (step 3.5). |
| „Създаването на профили е изключено“ when adding a user | Authentication → Settings → User actions → tick **Enable create (sign-up)**. |
| „Няма връзка със сървъра“ | No internet connection; the app needs internet to work. |

## Optional: check the rules in the console
Firestore → **Rules** → **Rules Playground** lets you test a request. For example: simulation type `get`, location `/otpuski/main`, Authenticated, provider `password`, and in the auth payload set `"email": "zahari@firma.bg"`. An admin, editor or viewer gets **Allowed**; an e-mail not in `otpuski_users` gets **Denied**.

## A note on accounts
Because admins create accounts from the app, Firebase's sign-up option must stay enabled. That means someone who knows the app's address could create a login for themselves, but it gives them nothing: without an entry in „Потребители“ they see only „Нямате достъп“, and Google's rules block all data.

## Free plan limits (Spark)
Cloud Firestore allows 1 GiB of data, 50,000 reads and 20,000 writes per day (each leave is one record, and opening the app reads them all once – a few hundred reads); Firebase Hosting allows 10 GB storage and 360 MB transfer per day. The whole schedule is a few kilobytes, so an office will use a tiny fraction of this. If a limit were ever reached, the app would pause until the next day. Nothing is charged on the Spark plan.

<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to start a working copy of the current auth template..


## 1. Start a new project

Open Git Bash (Windows) or Terminal (Mac). Go to your lectures folder.

Clone the **current MEN auth template** shared by your instructor. The example URL below is from the current template's package.json. Use the instructor's repository URL if it differs.

```bash
git clone https://github.com/SEB-PT-10/men-auth-template.git open-house
cd open-house
```

Check your `server.js`. You should see `/auth/signup`, `/auth/signin`, `/auth/signout`, and `/dashboard`. You should have `views/partials/head.ejs` and `app.use(express.static('public'))`.

> If your auth URLs have hyphens (for example, `/auth/sign-in`), you have an older version. Use the current template before continuing.

Remove the Git history of the template **only inside your new open-house folder**, then start your own repository.

```bash
rm -rf .git
git init
git branch -M main
npm install
code .
```

## 2. Connect the application

Confirm that `.gitignore` includes `.env` and `node_modules`.

Create `.env` (or use `.env.example` if your template has it).

```text
MONGODB_URI=
SESSION_SECRET=
```

Use a **new database** for this project. For local MongoDB, for example:

```text
MONGODB_URI=mongodb://127.0.0.1:27017/open-house
```

If you use Atlas, use your own connection string with the `open-house` database name instead.

Generate a session secret:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copy the result into `SESSION_SECRET`. Keep the values private.

## 3. Test the template

```bash
nodemon server.js
```

Open [http://localhost:3000](http://localhost:3000).

- Create an account.
- Visit the dashboard.
- Sign out and sign in again.
- Confirm that MongoDB is connected in your terminal.

If this does not work, fix it before adding new features.

```bash
git add .
git commit -m "Start Open House from auth template"
```

## 4. Prepare the static files

From the project folder:

```bash
mkdir -p public/images
touch public/style.css
```

Save these provided files in `public/images/` (open each link and save the SVG file):

- [favicon.svg](./assets/favicon.svg)
- [property-placeholder.svg](./assets/property-placeholder.svg)

The original [house logo](./assets/logo.svg) is also provided. We will paste its SVG into our navbar so CSS can change its color.

> Our auth template already uses `express.static('public')`. A file in `public/images/` is available at `/images/filename.svg` in the browser. Do not include `public` in the URL.

🎓 **You Do:** Open [http://localhost:3000/images/favicon.svg](http://localhost:3000/images/favicon.svg) to confirm Express can serve your static files.

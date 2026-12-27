# Nemo

Nemo is a simple lost-and-found web application for college and university campuses. It is built for students, staff, and campus administrators who need an easy place to report lost or found belongings, search for missing items, and contact each other without sharing phone numbers or email addresses publicly.

## Features

* **Report lost or found items:** Post an item by choosing whether it was lost or found and adding its name, category, location, date, description, and your contact details. No account or sign-up is needed.
* **Search and filter:** Search by keyword (across item name, description, and place) and filter by type (**Lost** or **Found**) and category (**Electronics**, **ID and cards**, **Keys**, **Books and notes**, **Bags**, **Clothing**, or **Other**).
* **Automatic possible matches:** On any unreturned item's page, Nemo automatically suggests up to 3 possible matches from the opposite list (lost vs. found) in the same category.
* **Private messaging:** Anyone can send a message with their name and contact details on an item's page. Messages stay hidden from the public—only the person who reported the item can read them using their secret code.
* **Secret code management:** Right after reporting an item, you receive an 8-character secret code (shown once) to check incoming messages and mark the item as returned.
* **Returned items counter:** The home page shows how many items have been successfully returned so far.
* **Admin panel:** A PIN-protected page where campus staff can view every item (including older hidden items and returned items), see reporter contact details, delete posts, and download all records as a CSV spreadsheet.

## How to install

**What you need:** A laptop running Windows, macOS, or Linux, and **Python 3** (version 3.9 or newer). No external database servers or extra software are required.

1. **Install Python** Download Python 3 from [python.org/downloads](https://www.google.com/search?q=https%3A%2F%2Fwww.python.org%2Fdownloads%2F) and run the installer.

   * **Windows tip:** Check the box **Add python.exe to PATH** before clicking **Install Now**.
   * Open Command Prompt (Windows) or Terminal (macOS/Linux) and verify Python is installed:

   ```bash
   python --version
   ```

   *(On macOS or Linux, use `python3` if `python` is not recognized.)*

2. **Open the project folder** Download and extract the Nemo folder (or clone it with Git), then move into it in your terminal:

   ```bash
   cd path/to/nemo
   ```

3. **Create and activate a virtual environment** This keeps Nemo's add-on packages neatly separated from the rest of your computer.

   Windows (Command Prompt):

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   macOS / Linux:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

4. **Install the required packages** This installs Flask (which runs the website) and python-dotenv (which reads your settings file):

   ```bash
   pip install -r requirements.txt
   ```

5. **Create your `.env` settings file** Copy the example file `.env.example` to a new file named `.env`:

   Windows:

   ```bash
   copy .env.example .env
   ```

   macOS / Linux:

   ```bash
   cp .env.example .env
   ```

   Open `.env` in any text editor (such as Notepad, TextEdit, or VS Code) and replace the sample values for `SECRET_KEY` and `ADMIN_PIN` with your own values.

6. **Create the local database** Run this command to create `nemo.db` and fill it with 11 sample campus items so you can try everything right away:

   ```bash
   python setup_db.py --sample
   ```

   *(If you prefer an empty database, run `python setup_db.py` instead. To wipe the database and start fresh later, add `--reset`, such as `python setup_db.py --reset --sample`.)*

7. **Start Nemo**

   ```bash
   python run.py
   ```

   Open any modern web browser (Chrome, Edge, Firefox, or Safari) and go to `http://127.0.0.1:5050`. Press `Ctrl + C` in the terminal whenever you want to stop the app.

## Settings

Nemo reads its settings from the `.env` file in the main project folder. You must create this file before starting the app, and you should never upload `.env` to GitHub.

| Name | Meaning | Default |
| :--- | :--- | :--- |
| `SECRET_KEY` | **Required.** A long random piece of text used to keep admin login sessions secure. | None (must be set) |
| `ADMIN_PIN` | **Required.** The PIN code used to log into the Admin page. | None (must be set) |
| `PORT` | **Optional.** The port number Nemo runs on (`http://127.0.0.1:<PORT>`). | `5050` |
| `HIDE_AFTER_DAYS` | **Optional.** How many days an unreturned item stays on the home page before being hidden automatically. Admins can still see older items. | `30` |

## How to use

1. **Browse or search:** Open `http://127.0.0.1:5050` to view recent open items. Use the search box, **Type** dropdown, or **Category** dropdown to narrow down results.
2. **Post a lost or found item:** Click **I lost something** or **I found something** in the top menu, fill out the form, and click **Report item**. Your post appears immediately, and your phone number or email stays private (only the admin can see it).
3. **Save your secret code:** Right after submitting, Nemo shows an 8-character secret code. **Write it down**—it is shown only once and cannot be looked up again on the site.
4. **Check possible matches or send a message:** Click any item to view its details and up to 3 **Possible matches**. Use the form on that page to send a private message to the person who posted it.
5. **Read messages and mark as returned:** On your item's page, enter your secret code under **Did you report this?** and click **Open messages**. Once the item is back with its owner, click **Mark as returned** to remove it from the public list.
6. **Use the Admin page:** Click **Admin** in the footer, enter your `ADMIN_PIN`, and you can view all items, see reporter contact details, delete items, or click **Download as CSV**.

*(Note: If an older item is no longer visible on the home page, it was either marked as returned, deleted by an admin, or is older than `HIDE_AFTER_DAYS`.)*

## Folder structure

```text
nemo/
  run.py                  Starts the Nemo website after checking settings and the database
  setup_db.py             Creates nemo.db (and can load sample items or reset the database)
  requirements.txt        Lists the two Python packages Nemo needs (Flask and python-dotenv)
  .env.example            Template file to copy when creating your .env settings file
  LICENSE                 MIT open-source license
  app/
    __init__.py           Creates the web app and loads settings from .env
    db.py                 Connects to nemo.db, saves items, and creates secret codes
    schema.sql            Defines the database tables for items and messages (claims)
    items.py              Handles public pages: home, search, reporting, messages, and /api/items
    matcher.py            Finds possible matches between lost and found items
    admin.py              Handles admin PIN login, deleting items, and CSV downloads
    templates/            HTML page layouts for every screen in the app
    static/style.css      Colors, fonts, and layout styling for the website
  data/sample_items.csv   11 example campus lost-and-found items for testing
  tests/test_app.py       Automated tests that check the app works properly
```

## API

Nemo includes two data links if you want to pull item data directly:

* `GET /api/items` — Returns currently open items in JSON format (supports `q`, `kind`, and `category` filters). No API key is needed, and private contact details and secret codes are never included.
* `GET /admin/export.csv` — Downloads a CSV spreadsheet (`nemo-items.csv`) of all items. You must be logged in as an admin with your `ADMIN_PIN` to open this link.

## Testing

Run the built-in test suite from the project folder (with your virtual environment active):

```bash
python -m unittest discover -s tests
```

There are 6 automated tests in `tests/test_app.py` covering reporting, validation, hiding old items, possible matches, API privacy, and admin PIN protection. All 6 should pass.

## Database

All data is stored locally on your laptop in a single SQLite file named `nemo.db`, which is created when you run `setup_db.py`. Nothing is sent to the cloud, so no internet connection is needed once setup is complete.

## FAQ

**Is there an admin page?** Yes. Click **Admin** at the bottom of any page and log in using the `ADMIN_PIN` from your `.env` file.

**Can I use it without internet?** Yes. You only need internet once to download Python and install the two packages in `requirements.txt`. After that, Nemo runs completely offline on your laptop.

**How does matching work?** When you view an unreturned item, Nemo compares it against unreturned items of the opposite type (lost vs. found) in the same category. It gives 2 points for each shared word in the title and description (ignoring common words like "the", "a", or "my") and 1 extra point if the location is the same. Items scoring at least 3 points are shown under **Possible matches**, up to 3 items.

## Screenshots

<img src="screenshots/home1.png" alt="Nemo home page" />

<img src="screenshots/claim1.png" alt="Claiming an item" />

<img src="screenshots/claim2.png" alt="Viewing messages" />

<img src="screenshots/report1.png" alt="Reporting an item" />

<img src="screenshots/item1.png" alt="Item details" />

<img src="screenshots/report2.png" alt="Report confirmation" />

<img src="screenshots/export.png" alt="Admin export" />


## License

This project is under the MIT License. See the `LICENSE` file for details.

So much to do!

Requirements
---
  * Python 3

Installation for development
---
These were written for MacOS, but probably work fine on Linux.  All steps except #1 assume you're working from the repository's root directory.

  1. Clone the repo:
  ```
  $ git clone https://github.com/ValleyCommunityWorkspace/weather-station-server.git
  $ cd weather-station-server
  ```
  2. Create and activate Python virtual environment:
  ```
  $ python3 -m venv py3-venv
  $ source py3-venv/bin/activate
  ```
  3. Update pip and install requirements:
  ```
  (py3-venv) $ pip install --upgrade pip
  (py3-venv) $ pip install -r requirements.txt
  ```
  4. Assuming this will not be used in a production context, create a link to use the development settings:
  ```
  $ ln weatherstation/weatherstation/settings-dev.py weatherstation/weatherstation/settings.py
  ```
  5. Initialise a local (SQLite) database.
  ```
  (py3-venv) $ cd weatherstation
  (py3-venv) weatherstation $ python manage.py migrate
  ```
  6. Start a local server.
  ```
  (py3-venv) weatherstation $ python manage.py runserver
  ```

Workflows
---

Setup for WiFi connected stations

Setup for isolated stations

Account management

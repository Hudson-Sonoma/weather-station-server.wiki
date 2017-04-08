So much to do!

## Requirements
  * Python 3

## Installation for development

These were written for MacOS, but probably work fine on Linux.

  1. Clone the repo:
  ```
  $ git clone https://github.com/ValleyCommunityWorkspace/weather-station-server.git
  $ cd weather-station-server
  ```
  2. Create and activate Python virtual environment:
  ```
  weather-station-server $ python3 -m venv py3-venv
  weather-station-server $ source py3-venv/bin/activate
  ```
  3. Update pip and install requirements:
  ```
  (py3-venv) weather-station-server $ pip install --upgrade pip
  (py3-venv) weather-station-server $ pip install -r requirements.txt
  ```
  4. Assuming this will not be used in a production context, create a link to use the development settings:
  ```
  (py3-venv) weather-station-server $ ln weatherstation/weatherstation/settings-dev.py weatherstation/weatherstation/settings.py
  ```
  5. Initialise a local (SQLite) database.
  ```
  (py3-venv) weather-station-server $ cd weatherstation
  (py3-venv) weatherstation $ python manage.py migrate
  ```
  6. Start a local server.
  ```
  (py3-venv) weatherstation $ python manage.py runserver
  ```

## Workflows
[[sequence diagram source]] used at [websequencediagrams](https://www.websequencediagrams.com/) to make these

### Setup
High-ish level overview of setting up a weather station:

![UML Sequence Diagram for setting up a weather station](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgV2VhdGhlciBTdGF0aW9uIFNldHVwCgpTZW5zb3ItPgACBjogSWRsZQoKb3B0IEJvdGggYnV0dG9ucyBwcmVzc2VkCiAgbm90ZSBvdmVyIAArCFN0YXJ0IENhcHRpdmUgQ29uZmlnCgogIFBob25lAFAKQ29ubmVjdCB0bwAcECAARActPgAuBQAmBWZpZ3VyZSBtZSEAZw0AGgdQaWNrIEFQLCBlbWFpbCwgZXRjLgBgElNldHRpbmdzCiAgADMSLACBNQtvcACBLBNhbHQgV2lGaQBoBQCBdgUAgWkUAIFLC0FQAB8FAIJICnJ2ZXI6IDEyM0FCQyBiZWxvbmdzIHRvIHNvbWVvbmVAc29tZXdoZXJlLm5ldABPEQA4BlJlZ2lzdGVyAD8IACIdAG0GAII-CUVtYWlsAAwmAINDCXdlAHgTAIIfCXJlIEFQIEluZm8sIGRpc2MAg00GAIIWBQogIGVsc2UgU3RhbmQgQWxvbmUAKx0AgzUFIGFkZHJlc3MgZm9yIGxhdGVyCiAgZW5kCiAgCmVuZAoK&s=default)

### Station RTC sync
![Diagram of Weather Station uploading weather data and correcting its RTC](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgV2VhdGhlciBTdGF0aW9uIFVwbG9hZCAtIHRpbWUgc3luYwoKbm90ZSBvdmVyIFNlbnNvcjogTm90ZSBSVEMAIQUKABAGLT5TZXJ2ZXI6IFNlbmQgdwBSB2RhdGEANQ0AHgYAPQUAXwVQT1NUIHdhcyByZWNlaXZlZAAbE1Byb2Nlc3MARwYAYQYtPgCBBQhBY2sAYQ0sIGluY2x1ZGUASgggYW5kIGN1cnJlbnQAgSwGAIFAEkFkanVzdCBSVEMK&s=default)

Data upload
TODO

Account management


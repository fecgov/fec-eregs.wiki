### Summary
The eregs API and parsing functions reside in the same repository. As the repository has evolved, the programming language versions and their packages needed to support both functions have diverged. 

In particular--and specific to the need to run the eregs API locally while also being able to parse the regulations locally--as of December 12, 2020, eregs uses:

- two different Python versions
  - 3.7.9 for running the eregs API
  - 3.6.1 for parsing the FEC's regulations

- a different set of requirements files
  - requirements.txt and requirements_dev.txt for running the eregs API
  - requirements-parsing.txt for parsing the FEC's regulations

A high-level skeleton for running the API and parsing the regulations locally is:
- use two (2) terminals, one for running the eregs API and the other for parsing
  - Try starting with a brand new pyenv environment in each terminal:
     - Parser terminal: 
       - `pyenv virtualenv 3.6.1 eregs-parsing`
       - `pyenv activate eregs-parsing`
       - `pip install -r requirements-parsing.txt`

     - eregs API terminal: 
       - `pyenv virtualenv 3.7.9 eregs`
       - `pyenv activate eregs`
       - `pip install -r requirements.txt`
       - `pip install -r requirements_dev.txt`
     - If you run into any problems at this point,  it's not an eregs issue--it's likely a pyenv/brew issue which can most likely be resolved with updating brew and pyenv.
  - Ensure a file named local_settings.py is in the project root. The content of the file is available by searching Slack (it's in the #gettingstarteddev channel: https://fecgov.slack.com/archives/C5SG6NXEY/p1607780508095800)
  - Or you can add the following lines to `local_settings.py`:

```
API_BASE = 'http://localhost:8000/api/'
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'eregs_local',
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```

  - API terminal:  
    ```
    $ rm -rf node_modules/
    $ npm install  #  be  sure you are using the correct npm by `nvm use <version in config.yml>`
    $ npm run build
    $ dropdb eregs_local #  be sure you are using the correct PostgreSQL version
    $ createdb eregs_local
    $ python manage.py migrate
    $ python manage.py compile_frontend
    $ python manage.py runserver
    ```
  - Once the API is running locally, move on to the next step, keep the window open and move on to the next step in the parser terminal
  - Parser terminal:
    ```
     $ python load_regs/load_fec_regs.py local
    ````
  - Success is indicated by: 
    - no error
    - a parser that terminates
    - inspection of http://localhost:8000/ shows all 45 regulations parsed

### Setup the local eregs API to run against the live eregs API
If you aren't working on the parser, you may want to just configure the application to run against the live API:

```bash
$ echo "API_BASE = 'https://fec-prod-eregs.app.cloud.gov/regulations/api/'" >> local_settings.py
```
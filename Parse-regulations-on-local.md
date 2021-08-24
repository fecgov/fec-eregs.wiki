### Summary
The eregs API and parsing functions reside in the same repository. As the repository has evolved, the programming language versions and their packages needed to support both functions have diverged. 

In particular--and specific to the need to run the eregs API locally while also being able to parse the regulations locally--as of August 24, 2021, eregs uses:

A high-level skeleton for running the API and parsing the regulations locally is:
- Use two terminals, one for running the eregs API and the other for parsing 
  - Python **3.7.9** for running the eregs API
  - Python **3.6.1** for parsing the FEC's regulations

- Install two different set of requirements files
  - **requirements.txt** and **requirements_dev.txt** for running the eregs API
  - **requirements-parsing.txt** for parsing the FEC's regulations

How to setup two terminals (eregs API and regulation parsing)
- Setup API terminal: 
  - Create Python virtualenv and clone fec-eregs repo
    ```
    $ pyenv virtualenv 3.7.9 eregs
    $ pyenv activate eregs
    $ git clone git@github.com:fecgov/fec-eregs.git
    ```
  - Install node dependencies (check circalci/config.yml--as of August 24, 2021)
    ```
      $ nvm install v10.16.0
      $ nvm use 10.16.0
      $ nvm alias default 10.16.0
      $ npm install -g grunt-cli
      $ npm install
      $ npm run build
    ```
  - Install Python dependencies
    ```
    $ rm -rf node_modules/ # if exist
    $ pip install -r requirements.txt
    $ pip install -r requirements_dev.txt
    $ pip install -r requirements_test.txt
    $ pip freeze # check the packages and libraries version installed
    $ npm install
    $ npm run build
    $ python manage.py migrate
    $ python manage.py compile_frontend   
    ```
  - Create local_settings.py (first time need) and point to prod eregs api
    ```
    $ echo "API_BASE = 'https://fec-prod-eregs.app.cloud.gov/regulations/api/'" >> local_settings.py
    $ python manage.py runserver
    ```
  - Test local eregs api
    ```
    http://127.0.0.1:8000/
    ``` 
  - Once the eregs API is running locally, keep the terminal open.
    - Replace the following lines to `local_settings.py`:
    ```
    API_BASE = 'http://localhost:8000/api/'
    DATABASES = {
      'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'eregs_local',
        'HOST': '127.0.0.1',
        'PORT': '5432',
      }
    }
    ```
  - recreate eregs_local database (current version is PostgreSQL 11)
    ```
    $ dropdb eregs_local
    $ createdb eregs_local
    ```

- Setup parser terminal: 
  - Open a new terminal and go to eregs repo
    ```
    $ pyenv virtualenv 3.6.1 eregs-parsing
    $ pyenv activate eregs-parsing`
    $ pip install -r requirements-parsing.txt
    ```
  - Start to parse the regulation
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
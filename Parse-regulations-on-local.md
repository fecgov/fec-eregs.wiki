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
  - Install dependencies (check circleci/config.yml--as of August 24, 2021)
    ```
    $ nvm install v10.16.0
    $ nvm use 10.16.0
    $ nvm alias default 10.16.0
    $ npm install -g grunt-cli
    ```
  - Install Python / Node dependencies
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
  - Create **local_settings.py** (first time need) and point to prod eregs api, to make sure local eregs API work correctly.
    ```
    $ echo "API_BASE = 'https://fec-prod-eregs.app.cloud.gov/regulations/api/'" >> local_settings.py
    $ python manage.py runserver
    ```
  - Test local eregs API. It will show all 45 regulations (5 mins).
    ```
    http://127.0.0.1:8000/
    ```
  - Replace the following lines in **local_settings.py**:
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
  - Re-create eregs_local database (current version is PostgreSQL 11) 
    ```
    $ Ctrl + C # stop API server
    $ dropdb eregs_local
    $ createdb eregs_local 
    ```
  - Run migrate and start server
    ```
    $ python manage.py migrate
    $ python manage.py runserver
    ```
  - Once the eregs API server is running, keep the terminal on.
   

- Setup parser terminal: 
  - Open a new terminal and go to eregs repo. Create Python virtualenv 3.6.1 and activate it.
    ```
    $ pyenv virtualenv 3.6.1 eregs-parsing
    $ pyenv activate eregs-parsing`
    $ pip install -r requirements-parsing.txt
    ```
  - Start to parse the regulation, It will take about 10 minutes.
    ```
    $ python load_regs/load_fec_regs.py local
    ````

- Success is indicated by: 
  - Check message display in eregs API terminal which should include **204** successful code. 
    <br />e.g. "/api/layer/formatting/cfr/2021-annual-1/1 HTTP/1.1" 204 0..."
  - Check message display in parser terminal which should finish all regulations, the last one is 9039.
    <br />e.g. "Export output - 11 CFR 9039, Destination: http://localhost:8000/api..."
  - Check local eregs_local database. 
    <br />e.g. There are 45 rows in regcore_notice table and 5553 rows in regcore_document table in 2021.
  - Test local eregs API. It will show all 45 regulations in new year.
  ```
  http://127.0.0.1:8000/
  ```

### Setup the local eregs API to run against the live eregs API
If you aren't working on the parser, you may want to just configure the application to run against the live API:

```bash
$ echo "API_BASE = 'https://fec-prod-eregs.app.cloud.gov/regulations/api/'" >> local_settings.py
```
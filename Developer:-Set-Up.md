Refer to requirements.txt for all the Python modules needed. Project is built with Python 3.8.

## Backend ##
1. Make sure Postgres is setup:
    - Currently, only local server is available
    - Default Database Connection is:
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': '1234',
        'HOST': 'localhost',
        'PORT': '8888'
2. Run the following script to load all parse tables
    - `/bin/bash /Users/calderlund/UWPathGithub/Data-Parsing/PopulateDatabase.sh`
    - Use optional `--python3` flag if you use `python3` instead of `python`
    - Check logs to verify that data was added correctly
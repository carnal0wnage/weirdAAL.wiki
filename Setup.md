# Setup

WeirdAAL uses python3. It will probably work with python 2.x but it's unsupported.

## setup infoz

`some setup instructions go here...`



# Set up the database

WeirdAAL uses a sqlite3 to store some data. This isn't optional. If you don't do this...Things. Will. Break.

```
$ python3 create_dbs.py 
created table: AWSKey
created table: recon
created table: services
```
# Proxy support
boto3 will pick up proxy variables from the environmental variables (tested on linux & OSX) 

check weirdAAL.py file to see where you can just put the ip:port of a proxy that supports SSL, this will override anything currently set while weirdAAL runs.
```
# os.environ['HTTPS_PROXY'] = 'https://127.0.0.1:8888'
```

# Ignoring local file changes
Important / sensitive files should be included in .gitignore but in the event one isnt you can do the below to tell git to ignore changes in it

You may want to run the following command to ignore changes to your $whatever.py file when you git pull in the future:
```
git update-index --assume-unchanged $whatever.py
```

To undo and start tracking again:
```
git update-index --no-assume-unchanged $whatever.py
```
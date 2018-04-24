# Setup

WeirdAAL uses python3. It will probably work with python 2.x but it's unsupported.

## setup infoz

`some setup instructions go here...`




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
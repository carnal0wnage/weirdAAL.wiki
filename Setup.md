Welcome to the weirdAAL wiki!

Setup


# Ignoring config.py changes

You may want to run the following command to ignore changes to your config.py file when you git pull in the future:
```
git update-index --assume-unchanged config.py
```

To undo and start tracking again:
```
git update-index --no-assume-unchanged config.ini
```
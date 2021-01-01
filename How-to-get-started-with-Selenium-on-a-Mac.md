Download Python "bindings" for Selenium. Bindings are just some code that enables you to write tests using the Python programming language. 

1. Make sure you have `pip` installed. `pip` is a Python's package manager. Basically, it allows you to get different code written in Python from they internet. Open Terminal and run `which pip`. You should see a path to the pip installation, i.e. `/usr/local/bin/pip`. If you don't, Google how to install `pip` .
2. Run `pip install selenium`. You should get a confirmation that Selenium was installed. If you get errors, try figuring them out.
3. OK, which browser will you run the tests in? The easiest to get started on a Mac with is probably Safari because you don't need to install a driver and it's already installed on every Mac. Open Safari and check if you have a Develop menu item in the menu bar.  If you don’t see the Develop menu, choose Safari > Preferences, click Advanced, then select “Show Develop menu in menu bar.”
4. Go to Develop → enable `Allow Remote Automation`.
5. Open the repository in Sublime Text -> open `evil_corp_smoke_test.py`.
Press "command" + B. If all goes well, a console view should open in Sublime and Safari should launch the test. If you get the dialog below, just click "Continue Session"

![Safari dialog](https://imgur.com/0VDfooZ.png)

6. The tests should run on the Evil Corp's website and you should see this in the Sublime Text console:

![Success!](https://imgur.com/LZcn7VP.png)

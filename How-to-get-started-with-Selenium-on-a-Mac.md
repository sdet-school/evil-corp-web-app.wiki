Download Python "bindings" for Selenium. Bindings are just some code that enables you to write tests using the Python programming language. 

1. Make sure you have `pip` installed. `pip` is a Python's package manager. Basically, it allows you to get different code written in Python from they internet. Open Terminal and run `which pip`. You should see a path to the pip installation, i.e. `/usr/local/bin/pip`. If you don't, Google how to install `pip` .
2. Run `pip install selenium`. You should get a confirmation that Selenium was installed. If you get errors, try figuring them out.
3. OK, which browser will you run the tests in? The easiest to get started on a Mac with is probably Safari because you don't need to install a driver and it's already installed on every Mac. Open Safari and check if you have a Develop menu item in the menu bar.  If you don’t see the Develop menu, choose Safari > Preferences, click Advanced, then select “Show Develop menu in menu bar.”
4. Go to Develop → enable `Allow Remote Automation`.
5. Cool. You're doing great. Now for the fun part, ready? Open Sublime Text, press "Command" + N to create a new file and copy-paste this script:
## bork-bot
![](https://pbs.twimg.com/media/D3D1m0bX0AAoprD?format=jpg&name=900x900)

### Purpose
bork-bot is a discord chatbot with a bunch of fun stuff to make the CKC chatroom better. We'll be hosting on AWS and using the base Discord framework instead of a bunch of premade stuff, as this is a learning project more than anything.

### Rules of the land
1. **Never leave hard-coded passwords, api keys, or sensitive data in the public facing code.** Everything should be configurable from secrets.
2. Try to keep the kanban clean. Any open issues should be assigned and documented when work is done. Before an issue is close, make sure you document the wiki!
3. While this project is pretty simple - there are a lot of things we can do to make it super streamlined. If you have an idea - bring it up.
4. Nothing makes it past the validate stage without testing! **This means that super lazy Adam person too.**
5. Automate. Everything.
6. **Please remember to use version control! Git is your friend.**

### local environment setup
The discord API framework has a hard dependency on Python 3.6 - anything higher will bork some of the async calls. I prefer working in an IDE like Atom or PyCharm - it's up to you, just make sure you're running the right python interpreter. The application will run on an Ubuntu node in the cloud - so knowing some linux fundamentals will be helpful as well.

Windows
* [Python 3.6](https://www.python.org/downloads/release/python-360/)
* [pip](https://www.liquidweb.com/kb/install-pip-windows/)
* `python -m pip install discord.py`

Mac/Linux
* `sudo apt install python36`
* `sudo apt install pip`
* `python -m pip install discord.py`

### Important Documentation
[Cogs - Logical Groups of Commands](https://github.com/adam-baker/bork-bot/wiki/Cogs-(Logical-Groups-of-Commands))


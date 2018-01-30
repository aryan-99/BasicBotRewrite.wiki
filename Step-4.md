## Installing discord.py [rewrite]
* Before starting this step, make sure you have the latest version of Python installed ([Download Python](https://www.python.org/downloads/))
* You must also download Git to install discord.py ([Download Git](https://git-scm.com/))
* Also ensure that you have installed Python to PATH - failing to do so will lead in errors later on
* Open command prompt and type this in:

```
python3 -m pip install -U git+https://github.com/Rapptz/discord.py@rewrite#egg=discord.py[voice]
```
* To install discord.py without voice support, simply remove "[voice]" - I recommend you install with voice though, as you may have use for it later
* If this error pops up, then simply replace `python` with `python3`:

```
'python' is not recognized as an internal or external command, operable program or batch file.
```

* If that displays the same error, then replace `python3` with `py`
* If the error persists, this means either you do not have administrator access or that you have not installed python to PATH

> ----------------------------------------------

### Proceed to [Step 5](https://github.com/hades-99/BasicBotRewrite/wiki/Step-5)
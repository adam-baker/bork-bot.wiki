One of the cool functions in the Discord bot framework is the idea of _Cogs_. A Cog is a logical grouping of commands that are abstracted from the main bot logic and grouped together. 

### How it works:   
Without going too deep into the inner-workings of the framework - there are two steps required to create and load a Cog into the bot.

1. You need to write the Cog class (this will be created in the cogs directory):
```python
from discord.ext import commands

#example Cog
class SampleCog(commands.Cog):
    
    def __ini__(self, bot):
        self.bot = bot

    # ----> Start commands here <----

# The setup function below is necessary. Remember we give bot.add_cog() the name of the class - in this case SampleCog.
# When we load the cog, we use the name of the file.
def setup(bot):
    bot.add_cog(SampleCog(bot))
```

2. Once this is completed, you need to add your cog to the `init_extenstions` array in `borkbot/borkbot.py:20`. _Note: this is only temporary, very quickly this will be abstracted into a configuration file of some sort._
```python
self.init_extensions = ['cogs.users', 'cogs.misc', 'cogs.samplecog'] # cogs is the method holding the samplecog class
```

Once this is done - the framework does it's thing and loads or commands! Nice and clean. If you have questions about how it works - I'd suggest digging around the discord.py framework code and API documentation. Really cool stuff. :)
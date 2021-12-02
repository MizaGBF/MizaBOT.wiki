Here, you'll find a simple guide on how this bot Cogs work and how you can make your own.  
Each Cog is a collection of commands for a specific purpose.  
Here's a link to the [discord.py documentation](https://discordpy.readthedocs.io/en/latest/ext/commands/cogs.html).  

### MizaBOT Cogs
All the Cogs are found in the **cogs** folder. A file for each cog, although nothing forbid you to do multiple cogs per file.  
[\_\_init\_\_.py](https://github.com/MizaGBF/MizaBOT/blob/master/cogs/__init__.py) is charged to load the cogs at the start.
A **Cog class** follow this exact format:   
```python
class YourCogName(commands.Cog):
    """Cog description"""
    def __init__(self, bot):
        self.bot = bot
        self.color = 0xf49242 # a color you picked up yourself, in hexadecimal
```  
The syntax of `class YourCogName(commands.Cog):` must be similar or [\_\_init\_\_.py](https://github.com/MizaGBF/MizaBOT/blob/master/cogs/__init__.py) won't pick up the cog.  

Next is the `startTasks` function:  
```python
    def startTasks(self):
        self.bot.runTask('your_task_name', self.this_cog_task)
```  
It's optional and allows you to run functions in the background (in this case, the function named `this_cog_task`).  

Next are command decorators:  
```python
    def isOwner(): # is a decorator
        async def predicate(ctx): # ctx can be either a command context or command interaction
            return ctx.bot.isOwner(ctx)
        return commands.check(predicate)
```  
This one can be placed on commands to limit its access to the bot owner.  
You are free to make whatever check you want but you can only put one per command.  
If the `predicate` returns True, the command is allowed.

Finally, the commands:  
```python
    @commands.slash_command(auto_sync=True, default_permission=True, name="anothe_name")
    @isOwner()
    @commands.cooldown(1, 10, commands.BucketType.guild)
    async def test(self, inter):):
        """The command description (Owner only)"""
        await inter.response.send_message(embed=self.bot.util.embed(title="Hello world", color=self.color))
```  
In this example, you can see a few things:  
1. The `@commands.slash_command` line defines a slash command which has been renamed to `another_name` (meaning the user must type `/another_name` to use it).  
If you are writing/testing a new command, it can takes a lot of time to be registered. Add `guild_ids=[your_server_id]` where `your_server_id` is for example your test server id, and the command will be usable almost instantly in this server.  
2. `@isOwner()` restrics the command usage to only the bot owner
3. `@commands.cooldown(1, 10, commands.BucketType.guild)` makes the command limited to 1 usage per 10 seconds in each server.
4. `inter.response.send_message` is the basic way to interact with the command author, in the channel where the command got invoked. We use a Discord Embed made using the `util` component to make it look nicer. You must **ALWAYS** send an interaction in those commands.
You can later edit the message sent using `inter.edit_original_message` or send another using `inter.followup.send`.  

### Save Data
What if you need to save data?  
Save data are set into [bot.py](https://github.com/MizaGBF/MizaBOT/blob/master/component/data.py) but if you are making your own cog and don't want to fiddle with it, you can use the `extra` variable.  
Here's a simple example:
```python
    @commands.slash_command(auto_sync=True, default_permission=True)
    @isOwner()
    async def input_test(self, inter, txt : str = commands.Param()):
        """This command save the txt variable (Owner only)"""
        self.bot.data.save['extra']['tutorial'] = txt
        self.bot.data.pending = True # to tell the bot we changed something
        await inter.response.send_message("Your message has been saved", ephemeral=True)

    @commands.slash_command(auto_sync=True, default_permission=True)
    @isOwner()
    async def output_test(self, inter):
        """This command retrieve the save data (Owner only)"""
        try:
            await inter.response.send_message(embed=self.bot.buildEmbed(title="You wrote", description=self.bot.data.save['extra']['tutorial'], color=self.color))
        except:
            await inter.response.send_message(embed=self.bot.buildEmbed(title="I didn't find what you wrote", color=self.color))
```  
1. The first command will save what your wrote after `/input_test` in `self.bot.data.save['extra']['tutorial']`  
2. `self.bot.data.pendingg` is raised, the bot will save automatically to the google drive (it checks the flag every 10 minutes or in case of a shutdown)
3. `/output_test` will display what you wrote earlier
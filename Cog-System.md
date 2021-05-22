# Cog System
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
    def isOwner(): # for decorators
        async def predicate(ctx):
            return ctx.bot.isOwner(ctx)
        return commands.check(predicate)
```  
This one can be placed on commands to limit its access to the bot owner.  
You are free to make whatever check you want but you can only put one per command.  
If the `predicate` returns True, the command is allowed.

Finally, the commands:  
```python
    @commands.command(no_pm=True, cooldown_after_parsing=True, aliases=['another_name'])
    @isOwner()
    @commands.cooldown(1, 10, commands.BucketType.guild)
    async def test(self, ctx):
        """The command description (Owner only)"""
        await ctx.send(embed=self.bot.util.embed(title="Hello world", color=self.color))
```  
In this example, you can see a few things:  
1. The `@commands.command` line specifies the command can't be send to the bot via DM, the cooldown won't be triggered if the parsing fails and it has another name `another_name` (meaning both `$test` and `$another_name` will trigger this command)
2. `@isOwner()` restrics the command usage to only the bot owner
3. `@commands.cooldown(1, 10, commands.BucketType.guild)` makes the command limited to 1 usage per 10 seconds in each server.
4. `ctx.send` is the basic way to send messages in the channel where the command got invoked. We use a Discord Embed made using the `util` component to make it look nicer.

### Save Data
What if you need to save data?  
Save data are set into [bot.py](https://github.com/MizaGBF/MizaBOT/blob/master/component/data.py) but if you are making your own cog and don't want to fiddle with it, you can use the `extra` variable.  
Here's a simple example:
```python
    @commands.command(no_pm=True, cooldown_after_parsing=True)
    @isOwner()
    async def input_test(self, ctx, *, txt : str):
        """This command save the txt variable (Owner only)"""
        self.bot.data.save['extra']['tutorial'] = txt
        self.bot.data.pending = True # to tell the bot we changed something
        await ctx.message.add_reaction('✅')

    @commands.command(no_pm=True, cooldown_after_parsing=True)
    @isOwner()
    async def output_test(self, ctx):
        """This command retrieve the save data (Owner only)"""
        try:
            await ctx.send(embed=self.bot.buildEmbed(title="Your wrote", description=self.bot.data.save['extra']['tutorial'], color=self.color))
        except:
            await ctx.send(embed=self.bot.buildEmbed(title="I didn't find what your wrote", color=self.color))
```  
1. The first command will save what your wrote after `$input_test` in `self.bot.data.save['extra']['tutorial']`  
2. `self.bot.data.pendingg` is raised, the bot will save automatically to the google drive (it checks the flag every 10 minutes or in case of a shutdown)
3. `$output_test` will display what you wrote earlier
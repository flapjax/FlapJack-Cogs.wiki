# Sfx cog tutorial

![](http://i.imgur.com/7drHiqr.gif)

Sound effects don't have to be hard as they used to be. Now you can include sound effects and text-to-speech in your own cog by using the Sfx cog as an API. The following class methods are available once you use `get_cog('Sfx')`. They will return `True` if queuing was successful, and `False` if queuing failed.

```python
    def enqueue_tts(self, vchan: discord.Channel,
                           text: str,
                            vol: int=None,
                       priority: int=5,
                          tchan: discord.Channel=None,
                       language: str=None):

    def enqueue_sfx(self, vchan: discord.Channel,
                           path: str,
                            vol: int=None,
                       priority: int=5,
                         delete: bool=False,
                          tchan: discord.Channel=None):
```
How do the arguments work?
- `vchan` is the discord voice channel object where the sound is to be played
- `text` is a string of the text to convert to TTS
- `path` is the path to the sound effect file
- `vol` **(optional)** is an integer from 0-100 specifying the volume
- `priority` **(optional)** is an integer for _**future**_ implementation of a prioirity queue
- `language` **(optional)** is a string for the [gTTS language](https://github.com/pndurette/gTTS#lang_list)
- `tchan` **(optional)** is the discord text channel object for _**future**_ implementation of text channel things

Just show me a friggin' example! *Fine...*
```python
from discord.ext import commands


class SfxTest:

    """Example cog using Sfx"""

    def __init__(self, bot):
        self.bot = bot
        self.sfx = bot.get_cog('Sfx')

    @commands.command(pass_context=True, no_pm=True)
    async def ttstest(self, ctx, *text: str):
        """Play a TTS clip"""

        vchan = ctx.message.author.voice_channel
        if vchan is None:
            await self.bot.say("You're not in a voice channel.")
            return
        text = ''.join(text)

        if not self.sfx.enqueue_tts(vchan, text):
            await self.bot("Failed to queue TTS.")

    @commands.command(pass_context=True, no_pm=True)
    async def sfxtest(self, ctx):
        """Play an sfx clip"""

        vchan = ctx.message.author.voice_channel
        if vchan is None:
            await self.bot.say("You're not in a voice channel.")
            return

        if not self.sfx.enqueue_sfx(vchan, '/data/sfxtest/your_sound.mp3'):
            await self.bot("Failed to queue sfx.")


def setup(bot):
    bot.add_cog(SfxTest(bot))
```

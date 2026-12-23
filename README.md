# test-repo


pip install -U discord.py
import discord
from discord import app_commands

class ModBot(discord.Client):
    def __init__(self):
        super().__init__(intents=discord.Intents.default())
        self.tree = app_commands.CommandTree(self)

await member.kick(reason=reason)
member.ban(reason=reason)
await member.timeout(datetime.timedelta(minutes=mins), reason=reason) with the moderate_members
await interaction.channel.purge(limit=amount) with manage_messages enabled.
Pass ephemeral=True when sending confirmation messages (await interaction.response.send_message(..., ephemeral=True)) so only the moderator sees the alert.
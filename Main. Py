import os
from telethon import TelegramClient, events

API_ID = int(os.getenv("API_ID"))
API_HASH = os.getenv("API_HASH")

client = TelegramClient("sharp_guy", API_ID, API_HASH)

@client.on(events.NewMessage(chats="@gokanigeria"))
async def alert(event):
    text = event.message.text.upper()
    if any(w in text for w in ["BONUS","FORM","SIMBA"]):
        print("ALERT! " + event.message.text)

client.start()
client.run_until_disconnected()

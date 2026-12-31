# What goes online and what stays on your computer

[Back to the description](../../README.en.md) &nbsp;&nbsp; [Русский](../privacy.md)

In short: your speech, screenshots, clipboard, notes and messages stay with you. The island goes online for the weather, exchange rates and updates, and when you ask for something that needs it.

## Stays on your computer

| What | How it is kept |
| --- | --- |
| Your voice | Recognised on this computer. To take the music out of the microphone, it is compared with what the computer plays. Neither is saved. |
| Clipboard | The history is encrypted. Passwords from password managers are not remembered. |
| Screenshots | Recent screenshots are encrypted. A screenshot becomes a file when you save it. To open or send an unsaved one, the island makes an ordinary copy and removes it the next time it starts. |
| Text from a picture | Windows itself reads it. |
| Screen recordings | Ordinary MP4 files in your Videos folder. |
| Shelf | The list is encrypted, the files stay where they are. |
| Messages | Taken from Windows notifications and kept only in memory until they are read. They never go to the disk. By default the AI on this computer makes the digest. |
| Assistant memory | A file on this computer: the latest actions, your own words and what you asked to remember. It holds no message texts and is never sent to an AI service. |
| Notes and reminders | A file on this computer. |
| Downloads | The island looks at unfinished files, the Steam log and the lists of torrent clients. It does not read browser history or addresses, and forgets the list of downloads when it restarts. |
| Games | Names of recent games, to offer them for a mode. |
| Programs without the Windows prompt | Windows keeps the list of programs you allowed. It cannot be changed without administrator rights, nor by voice. |
| Conversations with your own AI | The model runs on this computer and sends nothing anywhere. |
| Keys for AI services | Windows keeps them in Credential Manager. |

## Goes online by itself

| Why | Where and what |
| --- | --- |
| Weather | The MET Norway forecast service gets a place accurate to a kilometre. You choose the town; it is not guessed from the network. |
| Exchange rates | The rates of the Bank of Russia are downloaded. The amount you count is never sent. |
| Updates | The island asks whether a new version is out and downloads it. |

Don’t need the weather? Turn the module off, and it stops completely.

## Goes online only when you ask

- **Answers from the web.** When an answer needs the web, a short query such as “pancake recipe” goes to the Tavily search service or to Wikipedia. Under its terms Tavily may store queries and use them for training. The assistant’s memory, messages and files are not sent there. You can turn this off in the Assistant section, the AI tab.
- **Search, sites and video.** “Search the web” opens a results page in the browser, “open the site” checks whether the address exists, “play on youtube” looks for a clip on YouTube.
- **A reply in a messenger.** Telegram itself sends it, and you do not sign in to your account on the island.
- **A file or a screenshot in a chat.** Also through Telegram itself, and only after you press Send or agree aloud. For Discord the island only opens the chat and puts the file on the clipboard; you paste it.
- **A file for your phone.** With a QR code it goes straight over your home network. If you pressed “Over the internet”, turned on “Start over the internet” or made a link, the file travels through the Kite server. It is encrypted on your computer first, and the key exists only in the code and the link: the server sees the size, but not the file or its name, and stores nothing. Anyone you give the link to can open it.
- **Downloading your own AI.** The model (Hugging Face or ModelScope) and the engine (GitHub) are downloaded once. After that no internet is needed.

## If you connected an AI service

Until you connect an AI service yourself, the island does not contact any of them. Once you have connected Gemini, Groq, OpenRouter, Claude, ChatGPT, DeepSeek or another service:

- it gets the text of your question and the files you attached;
- the texts of new messages and the names go there only if you chose the service for the digest yourself and asked “what did I miss”;
- selected text goes there only after you choose what to do with it;
- requests to the assistant go only as text. The computer understands ordinary ones itself, and you choose who reads the rest, your own AI or the service. The sound never goes;
- what the service does with this depends on its own rules. For example, with free access to Gemini, Google may use your requests for its products.

To send nothing at all, download your own AI and choose “Own only” in the Assistant section, or do not connect a service.

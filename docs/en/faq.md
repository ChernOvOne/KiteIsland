# Questions and answers

[Back to the description](../../README.en.md) &nbsp;&nbsp; [Русский](../faq.md)

### Why does Windows show a blue window?

The program does not have a paid signature yet, so Windows does not know who made it and warns you. Click “More info”, then “Run anyway”. You can [check the file by its checksum](install.md#check-the-file).

### Is it free?

At the moment, yes.

### Does it work on Windows 10?

The program is meant for Windows 10 version 21H2 and later, 64-bit. Nobody has tested it on a real computer with Windows 10 yet. If you try it, [tell us](https://github.com/ChernOvOne/KiteIsland/issues/new/choose) how it went.

### Does it need the internet?

Not for voice, notes, screenshots, the clipboard or your own AI once it is downloaded. It does for the weather, exchange rates, search, updates and AI services. More: [what goes online](privacy.md).

### Do I need an AI?

No. The requests from [the list](voice.md), spelling and keyboard layout work without one. An AI answers questions, translates and rewrites text, and understands requests said entirely in your own words.

### Is the assistant always listening to me?

Only if you chose to call it by name. Then the microphone is on, but nothing except this computer processes the speech. With the shortcut, the microphone stays off until you press it.

### The assistant does not hear me

Click the Sound block and look at the bar under the microphone. If it does not move, choose another microphone there.

### Nothing arrives from Telegram

In Telegram open Settings, Notifications and Sounds, and turn on “Use Windows notifications”. If “You have a new message” comes instead of the text, turn on message preview there too. Telegram does not notify about a chat that is already open.

### Messages show up twice

The second pop-up is shown by Windows in the corner of the screen. The Messages module page has a button that opens its settings: turn off banners for the messenger there.

### A file did not go to Telegram

The Telegram window attaches the file, so the program has to be open. The file must not be empty or bigger than 2 GB, and instead of a folder choose the files inside it. If attaching fails, the chat stays open and you can send it right there.

### The island takes a lot of memory

Your own AI needs the most: it closes by itself after three idle minutes. Speech recognition keeps about 300 MB more if the assistant waits for its name. The “Save memory” switch frees them: Assistant, Voice.

### A song does not start

Check that the Yandex Music app is installed and you are signed in. If you listen to files on your computer, the assistant finds them by itself.

### I can’t see the island

It may be hidden behind the top edge: move the pointer there. Appearance, Island decides when it hides.

### A shortcut does not work

Most likely another program uses it. Choose a different one in Keys and commands.

### Will it get in the way of a game?

The island can hide when a game takes the whole screen. Modules you do not need can be turned off, and then they do not run at all.

### What will the assistant refuse to do?

It will not delete your files or touch your VPN. It shuts down the computer, empties the bin or sends a message only with your consent.

### Can I see the source code?

No, it is closed. This repository holds only the description and the installers.

### What inside was made by others?

Speech recognition: the GigaAM v4 model (MIT) and the sherpa-onnx library (Apache 2.0). Your own AI: the Qwen and Bonsai models (Apache 2.0) and the llama.cpp engine (MIT). Weather forecast: MET Norway. Fonts: Unbounded and Golos Text (SIL Open Font License 1.1). Thanks to their authors.

### Found a bug or have an idea?

[Tell us](https://github.com/ChernOvOne/KiteIsland/issues/new/choose). Everyone can read the discussions, so do not attach personal data: messages, addresses, keys, pictures with other people’s names.

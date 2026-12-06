# Haven: privacy

Applies to Haven 0.9.0 Public Beta.

Haven runs entirely on your PC. It has no accounts, no cloud service, no
ads and no tracking.

## Stays on your PC

- Your conversations and chats (`%LOCALAPPDATA%\Haven\chats.db`).
- Your memories (`%LOCALAPPDATA%\Haven\memory.db`), which you can view,
  edit or delete in Settings, under Memory.
- Your voice: microphone audio is turned into text on your PC and isn't
  kept. Recording clips for troubleshooting is off unless you turn it on
  in Settings → Diagnostics (it keeps at most 30 clips for 3 days).
- Settings and logs. Logs record timings and outcomes only, never what you
  or Haven said.

## Internet use

- **First launch only:** Haven downloads its language model from Hugging
  Face (huggingface.co). Like any download, this tells that server your IP
  address and which file was downloaded. Your conversations are not part of the download request.
- **Otherwise none.** Haven doesn't search the web, check for updates or
  send any data while you use it. It works with the internet disconnected.

## Microphone

Haven only listens while a voice conversation is on, and never while
you've muted it. Windows shows the microphone indicator whenever it's in
use.

## Deleting your data

- Delete a memory or a chat in Haven at any time.
- Uninstalling keeps `%LOCALAPPDATA%\Haven` so a reinstall keeps your
  data; delete that folder to remove everything, including the downloaded
  model.

## Questions

Email [Haven support](mailto:havenai.support@gmail.com) or ask on the [Issues page](https://github.com/DJMarsail/haven-website/issues). Don't post private
information there: it's public.

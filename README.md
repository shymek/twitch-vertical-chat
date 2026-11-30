# Vertical Chat for Twitch

A Chrome extension for portrait (9:16) monitors. When the window is in portrait orientation, the Twitch stream takes the full width and the chat sits below it, filling the rest of the screen.

It is Twitch's own chat, only repositioned with CSS, so emotes, chat settings and user cards work as usual. In a landscape window Twitch looks the same as always.

![Before and after](screenshots/store-1280x800.png)

## Installation

1. Download this repository (Code → Download ZIP) and unpack it.
2. Open `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the `twitch-vertical-chat` folder.
5. Reload the Twitch tab.

## Usage

- The chat has to be expanded (the arrow in the top right corner of the page). With the chat collapsed you get the regular Twitch layout.
- The expanded chat covers the channel info; collapse the chat to see it again.
- Theatre mode (Alt+T): the stream sits at the very top with the chat below it.
- The extension kicks in when the window is narrower than a 3:4 aspect ratio.

## License

[MIT](LICENSE). Not affiliated with or endorsed by Twitch.

# simplex-echo-bot

A minimal echo bot for [SimpleX Chat](https://simplex.chat) — the first messaging network with no user identifiers.

The bot connects to the SimpleX CLI over its local WebSocket API, listens for incoming direct messages, and replies with `Echo: <your message>`.

---

## What it does

- Echoes back every incoming text message
- Skips messages where the `sent` flag is true — ignores its own outgoing messages to prevent infinite loops
- Only handles direct messages — ignores group chats and non-text content
- Resolves contact names via `localDisplayName`, `displayName`, or profile fallback
- No external database, no SDK — runs in a single Python file with one dependency

---

## Requirements

- Python 3.10+
- [SimpleX Chat CLI](https://github.com/simplex-chat/simplex-chat) installed

---

## Setup

**1. Install the SimpleX Chat CLI:**

```bash
curl -o- https://raw.githubusercontent.com/simplex-chat/simplex-chat/stable/install.sh | bash
```

**2. Start the SimpleX WebSocket server (create a profile on first run):**

```bash
simplex-chat -p 5225
```

**3. In a second terminal, enable auto-accept and copy your address:**

```bash
simplex-chat
/auto_accept on
/address
/exit
```

**4. Clone this repo and install the dependency:**

```bash
git clone https://github.com/JnanaSrota/simplex-echo-bot
cd simplex-echo-bot
pip install -r requirements.txt
```

---

## Run

```bash
python echo_bot.py
```

Keep the WebSocket server (`simplex-chat -p 5225`) running in the other terminal.

---

## Usage

Connect your SimpleX app to the bot's address and send any text message. The bot replies with `Echo: <your text>`.

---

## How it works

```
SimpleX app  →  simplex-chat CLI (WebSocket :5225)  →  echo_bot.py
                          ↑                                  |
                          └──────────────────────────────────┘
                                  (reply via @displayName)
```

For each incoming `newChatItems` event:

1. If the message has `sent: true` (the CLI's own outgoing copy), it's skipped — this prevents infinite loops
2. The sender's display name is resolved from `localDisplayName` → `displayName` → `profile.displayName`
3. The bot sends `Echo: <text>` back using `@displayName <message>`

---

## Dependencies

| Package | Purpose |
|---|---|
| [`websockets`](https://pypi.org/project/websockets/) | WebSocket client to connect to the SimpleX CLI |

---

## License

MIT

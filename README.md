# Pechkin

**Personal email for all your domains, on your own server.**

Pechkin is a self-hosted mail server for one person. It brings mail from multiple domains into one inbox and remembers the exact address that received each message.

[Explore Pechkin](https://pechkin.01f.dev/) · [О проекте на русском](https://pechkin.01f.dev/ru/)

> **Project preview.** The source code and installation guide are still in preparation. The planned license is MIT. Watch this repository for release updates.

## One inbox, many addresses

Use `shop@example.org` for orders and `friends@example.net` for personal mail. With catch-all delivery enabled, you can give a service a new address without setting it up first. When you reply, Pechkin selects the address that received the message, even if you were blind-copied.

![Pechkin desktop inbox with a message delivered to friends@example.net](screenshots/inbox.png)

## How it works

- **Your own server.** One Go binary handles mail delivery, the web interface and search. SQLite stores the mailbox index.
- **Your preferred mail client.** Use the web inbox or connect Apple Mail, Thunderbird or Outlook via IMAP and SMTP Submission.
- **Optional Telegram notifications.** Get a notification when new mail arrives and review requests from agents.
- **Optional AI access.** Give an agent scoped access through the Model Context Protocol (MCP). By default, sending mail requires your approval in the web interface or Telegram.

## On mobile

The inbox shows the delivery address below each subject. In the reply editor, the **From** field matches that address.

| Inbox | Reply from the same alias |
| --- | --- |
| ![Mobile inbox with addresses from two domains](screenshots/mobile.png) | ![Reply editor with friends@example.net selected as the sender](screenshots/reply.png) |

The screenshots show the English web interface with fictional messages and example domains.

## Product preview gallery

The gallery illustrates the current project preview using fictional data. The public release and setup guide are still in preparation. The memory figure is the approximate application process usage, not the required VPS RAM.

![One inbox for all your projects](media/gallery/01-projects.png)

![All your domains side by side](media/gallery/02-inbox.png)

![Telegram notifications for rare incoming email](media/gallery/03-telegram.png)

![Optional AI-agent access](media/gallery/04-agent.png)

![A compact mail server running on your VPS](media/gallery/05-server.png)


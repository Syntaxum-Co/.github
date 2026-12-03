<div align="center">

```
 ███████╗██╗   ██╗███╗   ██╗████████╗ █████╗ ██╗  ██╗██╗   ██╗███╗   ███╗
 ██╔════╝╚██╗ ██╔╝████╗  ██║╚══██╔══╝██╔══██╗╚██╗██╔╝██║   ██║████╗ ████║
 ███████╗ ╚████╔╝ ██╔██╗ ██║   ██║   ███████║ ╚███╔╝ ██║   ██║██╔████╔██║
 ╚════██║  ╚██╔╝  ██║╚██╗██║   ██║   ██╔══██║ ██╔██╗ ██║   ██║██║╚██╔╝██║
 ███████║   ██║   ██║ ╚████║   ██║   ██║  ██║██╔╝ ██╗╚██████╔╝██║ ╚═╝ ██║
 ╚══════╝   ╚═╝   ╚═╝  ╚═══╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚═╝     ╚═╝
```

**Open-source software for teams that want to own their conversations.**

Chat and e-mail you can host yourself, with your data on your servers or encrypted so only you can read it.

[![Rimpo](https://img.shields.io/badge/Rimpo-team%20chat%20%2B%20AI%20agents-287D67?style=for-the-badge)](https://github.com/Syntaxum-Co/rimpo)
[![Agnusmail](https://img.shields.io/badge/Agnusmail-encrypted%20e--mail-0b0b0b?style=for-the-badge)](https://github.com/Syntaxum-Co/agnusmail-server)

</div>

---

<div align="center">
  <a href="https://github.com/Syntaxum-Co/rimpo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Syntaxum-Co/rimpo/main/public/rimpo-logo-dark.svg">
      <img src="https://raw.githubusercontent.com/Syntaxum-Co/rimpo/main/public/rimpo-logo.svg" alt="Rimpo" width="200">
    </picture>
  </a>

  <p><b>Team chat with AI agents, on your own servers.</b></p>

  [![Download](https://img.shields.io/badge/Download-latest%20build-287D67?style=flat-square)](https://github.com/Syntaxum-Co/rimpo/releases/latest)
  ![Matrix](https://img.shields.io/badge/protocol-Matrix-287D67?style=flat-square)
  ![Platforms](https://img.shields.io/badge/web%20·%20Windows%20·%20macOS%20·%20Linux%20·%20Android-182C38?style=flat-square)
  ![License](https://img.shields.io/badge/license-AGPL--3.0-182C38?style=flat-square)
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Syntaxum-Co/rimpo/main/docs/screenshots/workspace-dark.png">
  <img src="https://raw.githubusercontent.com/Syntaxum-Co/rimpo/main/docs/screenshots/workspace-light.png" alt="Rimpo workspace with rooms, a team conversation and an AI agent reply">
</picture>

Rimpo is a Matrix client that connects to any homeserver, such as your own Synapse or Tuwunel, so nothing goes through us. It supports end-to-end encrypted rooms, spaces and direct messages.

With the optional **Agent Gateway**, an AI agent gets its own Matrix account. You choose which rooms and people can use it and which provider it calls: OpenRouter, OpenAI, Anthropic, Qwen or DeepSeek. People ask it for help the same way they'd ask a colleague, and each reply shows which agent, provider and model wrote it. Before a prompt leaves, Rimpo says which provider will receive it.

The name comes from 隣保 (*rinpo*), Japanese for neighbors who look out for each other.

**[Download](https://github.com/Syntaxum-Co/rimpo/releases/latest)** · **[Self-hosting](https://github.com/Syntaxum-Co/rimpo#self-hosting)** · **[Agent Gateway](https://github.com/Syntaxum-Co/rimpo/blob/main/gateway/README.md)** · **[Roadmap](https://github.com/Syntaxum-Co/rimpo/blob/main/ROADMAP.md)**

---

<div align="center">

## ✉️ Agnusmail

**E-mail the server can't read.**

![End-to-end encrypted](https://img.shields.io/badge/end--to--end-encrypted-0b0b0b?style=flat-square)
![Post-quantum](https://img.shields.io/badge/ML--KEM--768%20%2B%20X25519-post--quantum-0b0b0b?style=flat-square)
![Python](https://img.shields.io/badge/Python%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0-0b0b0b?style=flat-square)

</div>

Agnusmail is an open-source, end-to-end encrypted e-mail backend.

- 🔒 **Encrypted on your devices.** Messages, attachments and key backups use OpenPGP with post-quantum hybrid encryption. The server stores and moves ciphertext only.
- 🪪 **Your wallet is your account.** Log in with Sign-In with Ethereum. The wallet signs every device key, so the server can't swap one without you. Passkeys are an optional login.
- 🌍 **Still works with regular e-mail.** Incoming mail is encrypted as soon as it arrives. You can send to normal mailboxes (clearly marked as not end-to-end encrypted), or send people without Agnusmail a password-protected message.
- 🐳 **Run it yourself.** API, worker and SMTP services come up with one `docker compose` command.

> **Status:** early and unaudited. The protocol is a draft that hasn't been externally reviewed yet, so don't rely on it for high-risk use.

**[Quick start](https://github.com/Syntaxum-Co/agnusmail-server#quick-start)** · **[Protocol spec](https://github.com/Syntaxum-Co/agnusmail-server/blob/main/docs/specs/protocol-v1.md)** · **[Threat model](https://github.com/Syntaxum-Co/agnusmail-server/blob/main/THREAT_MODEL.md)** · **[Self-hosting](https://github.com/Syntaxum-Co/agnusmail-server/blob/main/docs/self-hosting.md)**

---

## 🤝 Contributing

Issues and pull requests are welcome on both projects. Read the `CONTRIBUTING.md` in each repository before you start.

Found a security issue? Don't open a public issue. Follow the private reporting steps in [Agnusmail's SECURITY.md](https://github.com/Syntaxum-Co/agnusmail-server/blob/main/SECURITY.md).

<div align="center">
<sub><a href="https://syntaxum.com">syntaxum.com</a></sub>
</div>

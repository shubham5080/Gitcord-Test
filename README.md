<!-- Don't delete it -->
<div name="readme-top"></div>

<!-- Organization Logo -->
<div align="center" style="display: flex; align-items: center; justify-content: center; gap: 16px;">
  <img alt="AOSSIE" src="public/aossie-logo.svg" width="175">
  <img src="public/todo-project-logo.svg" width="175" />
</div>

&nbsp;

<!-- Organization Name -->
<div align="center">

[![Static Badge](https://img.shields.io/badge/aossie.org-228B22?style=for-the-badge&labelColor=FFC517)](https://aossie.org/)

</div>

<!-- Organization/Project Social Handles -->
<p align="center">
<!-- Telegram -->
<a href="https://t.me/StabilityNexus">
<img src="https://img.shields.io/badge/Telegram-black?style=flat&logo=telegram&logoColor=white&logoSize=auto&color=24A1DE" alt="Telegram Badge"/></a>
&nbsp;&nbsp;
<!-- X (formerly Twitter) -->
<a href="https://x.com/aossie_org">
<img src="https://img.shields.io/twitter/follow/aossie_org" alt="X (formerly Twitter) Badge"/></a>
&nbsp;&nbsp;
<!-- Discord -->
<a href="https://discord.gg/hjUhu33uAn">
<img src="https://img.shields.io/discord/1022871757289422898?style=flat&logo=discord&logoColor=white&logoSize=auto&label=Discord&labelColor=5865F2&color=57F287" alt="Discord Badge"/></a>
&nbsp;&nbsp;
<!-- Medium -->
<a href="https://news.stability.nexus/">
  <img src="https://img.shields.io/badge/Medium-black?style=flat&logo=medium&logoColor=black&logoSize=auto&color=white" alt="Medium Badge"></a>
&nbsp;&nbsp;
<!-- LinkedIn -->
<a href="https://www.linkedin.com/company/aossie/">
  <img src="https://img.shields.io/badge/LinkedIn-black?style=flat&logo=LinkedIn&logoColor=white&logoSize=auto&color=0A66C2" alt="LinkedIn Badge"></a>
&nbsp;&nbsp;
<!-- Youtube -->
<a href="https://www.youtube.com/@AOSSIE-Org">
  <img src="https://img.shields.io/youtube/channel/subscribers/UCKVVLbawY7Gej_3o2WKsoiA?style=flat&logo=youtube&logoColor=white%20&logoSize=auto&labelColor=FF0000&color=FF0000" alt="Youtube Badge"></a>
</p>

---

<div align="center">
<h1>Gitcord — GitHub × Discord Bot</h1>
</div>

**Gitcord** is an open-source Discord bot that bridges GitHub and Discord for open-source organizations. It lets contributors link their GitHub identity to Discord, receive real-time notifications for GitHub events, and manage social profiles — all from within Discord.

Built under [AOSSIE](https://aossie.org/) as part of **Google Summer of Code 2026**.

---

## 🚀 Features

- **GitHub Identity Linking**: Contributors verify their GitHub account via Discord using a bio-based verification flow (`/link` + `/verify-link`)
- **Real-time Notifications**: Get Discord DMs for PR merges, PR closes, PR reopens, issue reopens, and review comments
- **Social Profile Linking**: Link your X (Twitter) and LinkedIn profiles from Discord (`/profile set x`, `/profile set linkedin`)
- **Contributor Status**: View your GitHub link status, contributions, and social profiles with `/status`
- **Mentor Tooling**: CLI commands for mentors to list and manage verified contributor identities
- **CodeRabbit Integration**: Automatic reminders for pending CodeRabbit AI reviews

---

## 💻 Tech Stack

### Bot
- Python 3.11+
- [discord.py](https://discordpy.readthedocs.io/) — Discord API wrapper
- [PyGithub](https://pygithub.readthedocs.io/) — GitHub REST API

### Storage
- SQLite (via aiosqlite) — identity links, notifications, social profiles

### Infra
- Docker + Docker Compose
- GitHub Actions CI/CD

---

## 🏗️ Architecture Diagram

```
Discord User
    │
    ▼
Discord Bot (discord.py)
    │
    ├── /link, /verify-link  ──► IdentityLinkService ──► SQLite (identity_links)
    ├── /profile set x       ──► SocialProfileService ──► SQLite (social_profiles)
    ├── /status              ──► identity_links + social_profiles
    │
    ▼
GitHub REST Adapter (GitHubRestAdapter)
    │
    ├── Ingest Events (PR, Issues, Reviews, Assignments)
    ├── Notification Pass ──► NotificationEngine ──► Discord DM / Channel
    └── CodeRabbit Reminders
```

---

## 🔄 User Flow

### 1. Identity Verification
1. Contributor runs `/link <github-username>` in Discord
2. Bot generates a 10-character verification code
3. Contributor pastes code in their GitHub bio or a public gist
4. Contributor runs `/verify-link` — bot checks bio/gist, marks verified

### 2. Notifications
1. Bot periodically syncs GitHub events (configurable interval)
2. For each new event (PR merged, PR closed, issue reopened, etc.), bot looks up the verified Discord user
3. Sends a DM or channel message based on config

### 3. Social Profiles
1. Verified contributor runs `/profile set x myhandle`
2. Bot validates and stores the handle
3. `/status` shows GitHub + X + LinkedIn in one place

---

## 💻 Getting Started

### Prerequisites

- Python 3.11+
- Discord Bot Token
- GitHub Personal Access Token (with `repo` scope)

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot.git
cd Gitcord-GithubDiscordBot
```

#### 2. Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

#### 3. Configure Environment Variables

```bash
cp config/example.yaml config/config.yaml
# Edit config/config.yaml with your tokens and settings
```

#### 4. Run the Bot

```bash
ghdcbot --config config/config.yaml
```

Or with Docker:

```bash
docker compose up -d
```

For detailed setup instructions, see [INSTALLATION.md](./INSTALLATION.md).

---

## 🙌 Contributing

⭐ Don't forget to star this repository if you find it useful! ⭐

Thank you for considering contributing to this project! Contributions are highly appreciated and welcomed. To ensure smooth collaboration, please refer to our [Contribution Guidelines](./CONTRIBUTING.md).

---

## ✨ Maintainers

- [Shubham Shinde](https://github.com/shubham-shinde) — GSoC 2026 Contributor
- [Bruno Woltzenlogel Paleo](https://github.com/brunowp) — Mentor

---

## 📍 License

This project is licensed under the GNU General Public License v3.0.
See the [LICENSE](LICENSE) file for details.

---

## 💪 Thanks To All Contributors

Thanks a lot for spending your time helping Gitcord grow. Keep rocking 🥂

[![Contributors](https://contrib.rocks/image?repo=AOSSIE-Org/Gitcord-Test)](https://github.com/AOSSIE-Org/Gitcord-Test/graphs/contributors)

© 2026 AOSSIE

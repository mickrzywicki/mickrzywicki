## Hi there 👋 I'm Michał

**Software Engineer · Ruby on Rails** — based in Łódź, Poland, open to remote or hybrid work.

I have 5+ years of commercial experience building Rails applications. Most recently I've worked on a HIPAA-compliant healthcare app. I work on both the backend (APIs, integrations) and the Hotwire frontend, with a focus on code quality, security and thorough code review.

- 🔭 Recently: built a healthcare application on Azure with Ruby on Rails
- 🤖 Working with **Claude Code** every day: custom rules, agent workflows (Research → Plan → Implement) and multi-agent PR reviews
- 🏠 After hours: running a home lab with Proxmox, Docker, Home Assistant and Matter over Thread
- ⛵ Interests: sailing, motorcycles, electronics, smart home

### 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Languages | Ruby, SQL, Python, Bash |
| Frameworks | Ruby on Rails, Hotwire (Turbo, Stimulus), Hotwire Native, ViewComponents, Tailwind, dry.rb |
| Architecture | DDD, REST APIs |
| Data & infra | PostgreSQL, SQLite, Redis, Sidekiq, GoodJob, AWS S3, Azure Storage |
| Testing | RSpec, Minitest, Capybara, Selenium |
| DevOps | Docker, GitHub Actions (CI/CD), Git |
| AI tooling | Claude Code, HumanLayer, Gortex, RubyLLM |

### 🧪 Side projects

- **[cobi](https://github.com/mickrzywicki/cobi)** (Bash, Go): runs Claude Code agents in parallel, one task per isolated Incus container with its own private git clone. The containers hold no keys or git remotes and can only reach an allowlist of hosts, so an agent cannot push anything. A reviewer agent and a "senior" agent check each task's work. I then test it locally, take it over as staged changes and commit it myself. It includes a Go terminal UI, tmux integration and per-project images with the right language versions.
- **Home lab**: a Proxmox mini PC running Home Assistant on its own IoT VLAN, an ESP Thread Border Router, and self-hosted Docker services behind a Caddy reverse proxy, monitored with Beszel.

### 📫 Get in touch

[LinkedIn](https://www.linkedin.com/in/micha%C5%82-krzywicki)

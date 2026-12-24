<img src="terminal.svg" width="100%" alt="A terminal. whoami: arash, backend engineer, keeps sockets open and payments idempotent. uptime: about 6 years. interests: payments, tunnels, automation, AI agents, hypergraphs." />

Hey, I'm Arash 👋 I like software that has to keep working: connections that stay up, payments that happen exactly once, and automations nobody has to think about again.

I write mostly TypeScript, Go and Python, and I have a habit of building the tool instead of installing it. Then I break it on purpose to see what it does.

```console
$ systemctl status arash
● arash.service - builds things that stay up
     Loaded: loaded (Yerevan, UTC+4)
     Active: active (running)
     Status: "wiring tools into AI workflows, one MCP server at a time"
      Hints: open to new gigs and interesting problems
```

## `ls ~/projects`

**Networking**
- [**sluice**](https://github.com/devarashs/sluice): reverse tunnels, encrypted hops and port forwarding in one Go binary. An idle connection used to cost 6 file descriptors. Now it costs 2, and a test counts them.
- [**autossh-proxy**](https://github.com/devarashs/autossh-proxy): keeps SSH proxies alive and fails over to the next server on the same local port. Started as a bash script, as these things do.
- [**netforge**](https://github.com/devarashs/netforge): certificates, encryption and network diagnostics using only Go's standard library. The list of dependencies is empty, and it's staying that way.

**Apps and AI**
- [**rag-me**](https://github.com/devarashs/rag-me): a chatbot that answers questions about me and shows its sources. No RAG framework, because I wanted to know how it works. [Go ask it something](https://ask.devarash.icu).
- [**crypto-dono**](https://github.com/devarashs/crypto-dono): self-hosted crypto donations for streamers, with OBS alerts that survive OBS crashing.
- [**market-lens**](https://github.com/devarashs/market-lens): live order books from nine crypto exchanges, which disagree about almost everything, including the format.
- [**Cubby**](https://github.com/ZeroNode-Labs/cubby-server): self-hosted cloud storage on any S3-compatible backend. Still cooking.

**Science-ish**
- [**EC-h-Louvain**](https://github.com/devarashs/EC-h-Louvain): finding communities in hypergraphs.
- [**RL playground**](https://github.com/devarashs/implementation-for-stable-baselines3-gym): teaching agents to balance poles and drive up hills.

<details>
<summary><code>ls -a ~/projects</code></summary>
<br />

- [**Cubby Drive Client**](https://github.com/ZeroNode-Labs/cubby-drive-client): Android file manager for Linux servers over SFTP, in React Native and Kotlin.
- [**DirectPortForward-Go**](https://github.com/devarashs/DirectPortForward-Go): the port forwarder that grew up to be sluice.
- [**Facial attribute classification**](https://github.com/devarashs/facial_attribute_classification): ResNet-18, an LSTM and attention walk into a PyTorch script.

</details>

## `cat lessons-learned.md`

- **A test once deleted my real data.** Now my tests [refuse to run](https://github.com/devarashs/rag-me/blob/main/tests/conftest.py) if they can reach it.
- **My reward function paid 574 points for loitering and 144 for finishing.** The agent wasn't the one [with the bug](https://github.com/devarashs/implementation-for-stable-baselines3-gym/blob/main/lessons/1-shaped-reward.md).
- **One lucky seed scored a perfect 500.** I ran ten, and [two passed](https://github.com/devarashs/implementation-for-stable-baselines3-gym/blob/main/lessons/3-lucky-seed.md).
- **I had a clever idea about hypergraphs,** wrote the plan down first, ran it 30 times per variant, and [it mostly doesn't work](https://github.com/devarashs/EC-h-Louvain#results). Still one of my favourite repos.

## `cat stack.toml`

```toml
[languages]
main    = ["TypeScript", "Go", "Python"]
glue    = ["Bash", "Google Apps Script"]

[backend]
node    = ["NestJS", "Fastify", "Express"]
python  = ["FastAPI"]
data    = ["PostgreSQL", "Redis", "MongoDB", "DynamoDB", "SQLite"]

[ops]
runs_on = ["Linux", "Docker", "AWS", "Cloudflare"]
ships   = ["GitHub Actions"]

[frontend]
when_needed = ["React", "Next.js", "Electron"]
```

## `ping arash`

🤖 [Ask my AI](https://ask.devarash.icu) · 🌐 [devarash.icu](https://devarash.icu) · 💼 [LinkedIn](https://www.linkedin.com/in/arashsalehkhah) · ✉️ [me@devarash.icu](mailto:me@devarash.icu)

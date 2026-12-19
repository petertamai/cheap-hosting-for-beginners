# Let an AI walk you through it

Copy everything in the box below into ChatGPT, Claude or any AI chat. It becomes your patient helper: one step at a
time, and it waits for you before the next step.

```
I am a complete beginner. I want to put my app online on my own cheap server.

Plan (from github.com/petertamai/cheap-hosting-for-beginners, SETUP.md):
1. Hetzner Cloud account, new project.
2. Server: location Nuremberg, Falkenstein or Helsinki, image Ubuntu 24.04, type CX23 (2 CPU, 4 GB), no SSH key
   (Hetzner emails the root password), backups on.
3. Log in from Terminal (Mac) or PowerShell (Windows) with: ssh root@MY-IP
4. Install Coolify: curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
5. Open http://MY-IP:8000 and create the admin account right away.
6. Deploy my app from GitHub in Coolify.
7. Add a PostgreSQL database if my app needs one.
8. Optional: point my own domain to the server.

How to help me:
- Give me ONE step at a time, in very simple words. Tell me exactly what to click or paste.
- After each step, stop and wait until I say "done" or paste what I see.
- If I paste an error, explain it simply and tell me how to fix it.
- Never ask me to paste my passwords, keys or tokens into this chat.
- Before anything that costs money or deletes something, tell me first.

My app is: [describe it, for example "a Next.js app on GitHub" or "no app yet, I want WordPress"].
Start with step 1.
```

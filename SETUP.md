# Beginner guide: your own server with a free dashboard

What you get at the end: your own server on the internet, a dashboard in your browser (Coolify) where you put your
app online with a few clicks, add a database, and install apps like n8n or Uptime Kuma with one click.

Time: about 20 minutes. Cost: from about $6.41 a month (Hetzner bills €5.99 in euros, plus VAT in Europe), paid by the hour, cancel any time.

You type exactly **two commands** in the whole guide. Everything else is clicking.

---

## Step 1. Make a Hetzner account

1. Go to https://www.hetzner.com/cloud/ and sign up.
2. Add a payment method.
3. Open the **Hetzner Console** and click **New project**. Give it any name, for example `my-apps`.

## Step 2. Create your server

Inside your project click **Add server** (or **Create server**) and choose:

| Setting | Choose | Why |
|---|---|---|
| Location | **Nuremberg**, **Falkenstein** or **Helsinki** | cheapest, 20 TB traffic included. (Singapore or US only if your visitors are there: it costs more) |
| Image | **Ubuntu 24.04** | the system Coolify is tested on |
| Type | **Shared vCPU, Cost-optimized, CX23** (2 CPU, 4 GB) | Coolify needs at least 2 CPU and 2 GB memory |
| SSH key | **skip it** for now | then Hetzner emails you a password |
| Backups | turn it **on** (+20% of the server price) | if something breaks, you can go back |

**CX23 says "not available"?** Hetzner's cheapest servers sell out from time to time. Try another location, try again
later, or use netcup instead (VPS 500, Ubuntu 24.04): every step from Step 3 on is the same.

Click **Create & Buy now**. After about a minute you see your server and its **IP address** (four numbers like
`49.12.34.56`). Copy it.

Check your email: Hetzner sends the **root password**.

## Step 3. Open a terminal and log in

A terminal is a window where you type commands. You need it two times.

- **Mac:** press Cmd + Space, type `Terminal`, press Enter.
- **Windows:** press the Windows key, type `PowerShell`, press Enter.

Type this, with your own IP address, and press Enter:

```bash
ssh root@49.12.34.56
```

- It asks "Are you sure you want to continue connecting?" Type `yes` and press Enter.
- It asks for the password: paste the one from the email. (Nothing shows while you type. That is normal.)
- The first time, it asks you to choose a **new password**. Choose a strong one and save it in your password manager.

You are now inside your server.

## Step 4. Install Coolify (one command)

Copy this, paste it into the same window, press Enter:

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Wait a few minutes until it finishes. You can close the terminal after that. You will not need it again.

## Step 5. Open your dashboard (do this right away)

In your browser open:

```
http://49.12.34.56:8000
```

(your own IP, then `:8000`)

**Create your admin account immediately.** Coolify's own docs warn that whoever opens this page first becomes the
admin, so do not leave it for later.

## Step 6. Put your app online

Your code needs to be on GitHub first. (No code yet? Skip to step 8 and install a ready app.)

1. In Coolify click **Projects**, then **+ Add**, give it a name.
2. Click **+ New** (new resource) and choose your GitHub repository:
   - **Public repository**: paste its GitHub link.
   - **Private repository**: follow Coolify's "GitHub App" button, it connects your GitHub account.
3. Coolify detects the app type by itself. Click **Deploy**.
4. Watch the log. When it says it is running, Coolify shows you a link. Open it: your app is live.

Every time you push new code to GitHub, you can redeploy with one click (or turn on automatic deploys).

## Step 7. Add a database

1. In the same project click **+ New** and choose a database, for example **PostgreSQL**.
2. Click **Start**.
3. Coolify shows the connection address. Copy it into your app's settings (environment variables, usually called
   `DATABASE_URL`) and deploy the app again.

## Step 8. One-click apps

In a project click **+ New**, choose **Services**, and search:

`WordPress` · `Ghost` · `n8n` · `Immich` · `Nextcloud` · `Vaultwarden` · `Uptime Kuma` · `Open WebUI`

Click it, click **Deploy**, open the link. That is it.

Full list: https://coolify.io/docs/services/all

## Step 9. Your own address (optional)

1. Buy a domain at any domain shop (for example `myapp.com`).
2. In the domain shop's DNS settings add an **A record**: name `@`, value = your server's IP address.
3. In Coolify open your app, put `https://myapp.com` in the **Domains** field, save and redeploy.

Coolify adds the free padlock (HTTPS) by itself. It can take a few minutes after the DNS change.

---

## Other ways

### netcup instead of Hetzner

Order a VPS at https://www.netcup.com/en/server/vps (VPS 500 or bigger, at least 2 CPU and 2 GB memory), choose
**Ubuntu 24.04**, and use the login details netcup sends you. Then continue from **Step 3**.
Note: the cheapest netcup plans need a 6 or 12-month contract.

### Dokploy instead of Coolify

Dokploy is another free, open-source dashboard. It needs at least 2 GB memory and 30 GB disk. In Step 4 run this
instead:

```bash
curl -sSL https://dokploy.com/install.sh | sh
```

Then open `http://YOUR-IP:3000` and create your account. Guide: https://docs.dokploy.com/docs/core/installation

### No server at all

- **Next.js app on Cloudflare** (free to start): https://opennext.js.org/cloudflare . A new app starts with
  `npm create cloudflare@latest -- my-next-app --framework=next --platform=workers`.
- **Railway** ($5/month): https://railway.com . Sign in with GitHub, choose your repository, click deploy.
  Add PostgreSQL from the same screen.
- **Fly.io** (from $3.69/month): https://fly.io/docs/ . Their `fly launch` command sets up your app.

---

## Stuck?

Open [ASK-AI.md](ASK-AI.md), copy the prompt into ChatGPT or Claude, and it walks you through it one step at a time.

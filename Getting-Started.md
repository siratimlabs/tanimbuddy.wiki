
# 🐳🚀 Getting Started with TanimBuddy (Next.js + Tailwind + Docker Dev Containers)

Welcome to **TanimBuddy** — your Next.js playground without the messy local installs.  
Forget installing Node.js, npm, or wrestling with dependency hell.  
We’re going to run **everything** inside a Docker Dev Container, so your setup is:

✔️ Consistent across all machines  
✔️ Works instantly — no "But it works on my laptop" drama  
✔️ Hot-reloads when you code  

---

## 1️⃣ Install the Prerequisites

First, you need the tools that make the magic happen:

1. **Docker Desktop** 🐳  
   👉 [Download here](https://www.docker.com/products/docker-desktop)  
   Make sure it’s running — look for the little whale icon in your tray.

2. **Git** 🧬  
   👉 [Download here](https://git-scm.com/)  
   You’ll use it to clone the repo.

3. **VS Code** 💻  
   👉 [Download here](https://code.visualstudio.com/)  

4. **Dev Containers Extension for VS Code** 🛠  
   - Open VS Code  
   - Go to Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`)  
   - Search for **"Dev Containers"** and install it (by Microsoft)  

---

## 2️⃣ Clone the Repository

Open your terminal (Command Prompt, PowerShell, macOS Terminal — whatever you like) and run:

```bash
git clone https://github.com/siratimlabs/tanimbuddy.git
cd tanim-buddy
````

---

## 3️⃣ Setting Up Environment Variables (for App + Docker)

There are **two kinds** of environment variables you’ll use:

---

### **1. App Environment Variables**

These are things your Next.js app needs to run, like API keys.

1. In the root of your project, create a file named `.env`.

2. Add your keys:

   ```env
   # Example
   TWILIO_ACCOUNT_SID=your_sid_here
   TWILIO_AUTH_TOKEN=your_auth_token_here
   ```

3. Restart your dev server to load them.

---

### **2. Docker Environment Variables (for Permissions)**

These help Docker match your computer’s user ID, so you don’t get **"permission denied"** errors when saving files.

1. In the root of your project, **edit the same `.env` file** or create one if it doesn’t exist.

2. Add these lines **at the top**:

   ```env
   UID=1000
   GID=1000
   ```

   > If you’re on **Linux**, replace `1000` with your real UID and GID:
   > Run `id -u` for UID and `id -g` for GID in your terminal.

3. Your `docker-compose.yml` is already set up to use these:

   ```yaml
   user: "${UID}:${GID}"
   ```

4. Rebuild your Dev Container to apply changes:

   * Press `F1` in VS Code → **Dev Containers: Rebuild and Reopen in Container**

---

## 4️⃣ Open in Dev Container (Your Instant Development Environment)

> We’re now going to launch **TanimBuddy** inside a self-contained development environment — no local installs, no pollution of your machine.

1. Open **VS Code** in the `tanim-buddy` folder.
2. When VS Code detects the `.devcontainer` setup, you’ll see:

   > "Reopen in Container"
   > Click it. 🖱
3. VS Code will:

   * Pull the Node.js + Tailwind CSS + tooling image
   * Set up all dependencies in an isolated container
   * Mount your project inside `/app`
4. Once it’s done, you’ll be inside the container’s terminal — ready to roll.

---

## 5️⃣ Run the App in Development Mode (with Hot Reload)

Inside the Dev Container terminal, run:

```bash
npm run dev
```

Then open **[http://localhost:3000/](http://localhost:3000)** in your browser.
🎉 You should see the TanimBuddy homepage.
Every time you save a file, your browser will refresh automatically.

**Stopping the app:**
Press `CTRL + C` inside the terminal.

---

## 6️⃣ Production Mode (Optional)

Want to test what your users will see? Run the production build **inside Docker**:

```bash
docker build -t tanimbuddy-prod -f Dockerfile .
docker run -p 3000:3000 tanimbuddy-prod
```

---

## 7️⃣ Troubleshooting

💡 **Port already in use**
Edit `docker-compose.yml` (or run with `-p 3001:3000`) and visit [http://localhost:3001/](http://localhost:3001).

💡 **Changes not showing up in dev mode**
Make sure your `docker-compose.yml` has:

```yaml
volumes:
  - .:/app
  - /app/node_modules
```

And that **File Sharing** is enabled in Docker Desktop for your project’s folder.

💡 **Permission denied errors inside the container**
This usually happens if UID/GID in `.env` don’t match your host user.

* On Linux: update `.env` with `UID=$(id -u)` and `GID=$(id -g)`
* On macOS/Windows: `UID=1000` and `GID=1000` normally work.
  Then **Rebuild your Dev Container**.

---

## 🌟 That’s it!

You now have a fully reproducible, isolated **Next.js 15.4.6 + Tailwind CSS** environment running in Docker.
No Node.js install needed, no OS-specific headaches — just pure, unfiltered dev happiness.

🐳✨ Happy coding with **TanimBuddy**!

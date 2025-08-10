# 🚀 Getting Started (with Docker)

This guide will help you set up **TanimBuddy** locally using Docker.
No need to install Node.js, npm, or other dependencies — everything runs inside containers.

---

## **1. Install Prerequisites**

Before you begin, install:

* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* [Git](https://git-scm.com/)

Make sure Docker is running before continuing.

---

## **2. Clone the Repository**

Open your terminal and run:

```bash
git clone https://github.com/<your-org>/<your-repo>.git
cd tanim-buddy
```

---

## **3. Run in Development Mode (with Hot Reload)**

This will run the app in **Next.js development mode** with hot reload, so changes you make locally update instantly.

```bash
docker-compose up --build
```

Then open [http://localhost:3000/](http://localhost:3000) in your browser.
You should see the TanimBuddy homepage.

**Stopping the container:**
Press `CTRL + C` in the terminal or run:

```bash
docker-compose down
```

---

## **4. Run in Production Mode (Optimized Build)**

If you want to test the **production version** locally:

```bash
docker build -t tanimbuddy-prod .
docker run -p 3000:3000 tanimbuddy-prod
```

This will:

* Build the app with `npm run build`
* Run the app in production mode (`npm start`)

Access it again at [http://localhost:3000/](http://localhost:3000).

---

## **5. Environment Variables**

If the app requires environment variables:

1. Create a `.env` file in the project root.
2. Add variables like:

   ```
   TWILIO_ACCOUNT_SID=your_sid_here
   TWILIO_AUTH_TOKEN=your_auth_token_here
   ```
3. Restart your Docker container after adding or changing `.env`.

---

## **6. Troubleshooting**

* **Port already in use**: Change the port mapping in `docker-compose.yml` from

  ```yaml
  ports:
    - "3000:3000"
  ```

  to

  ```yaml
  ports:
    - "3001:3000"
  ```

  and access [http://localhost:3001/](http://localhost:3001).

* **Changes not appearing in dev mode**: Ensure the `volumes` section is present in `docker-compose.yml` and Docker Desktop file sharing is enabled.

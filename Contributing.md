# 🤝 Contributing to TanimBuddy

Thank you for your interest in contributing to **TanimBuddy**!
Whether you're a farmer advocate, backend expert, UI designer, or just curious — your help is welcome.

---

## 🧭 Contribution Areas

You can contribute to:

* ✨ Feature development
* 🐞 Bug fixes
* 📚 Documentation
* 🌍 Language localization (Tagalog, Cebuano, Ilocano)
* 🧪 Field testing feedback
* 🔌 Data integration (pest, weather, subsidy APIs)

---

## 🛠️ How to Contribute

### 1. Fork the Repositories

Start by forking:

* [tanimbuddy](https://github.com/siratimlabs/tanimbuddy)
* [bantayani](https://github.com/siratimlabs/bantayani)

Then clone locally:

```bash
git clone https://github.com/your-username/tanimbuddy.git
```

---

### 2. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

---

### 3. Code + Test

* Follow project structure and naming conventions
* Write clean, self-documenting code
* Add comments for complex logic
* Keep SMS responses short and in local dialect if relevant

---

### 4. Commit and Push

```bash
git add .
git commit -m "Add: [what you added or changed]"
git push origin feature/your-feature-name
```

---

### 5. Open a Pull Request

Go to your fork and click **New Pull Request**
Describe what you changed and why
Link any related issues if applicable

---

## 🧪 Testing Guidelines

* Test the SMS loop end-to-end
* Ensure replies are always:

  * Contextual
  * Accurate
  * Less than 160 characters
* Use the sandbox setup described in [Getting Started](https://github.com/siratimlabs/tanimbuddy/wiki/Getting-Started)

---

## 🧑‍🔧 Development Standards

* Lint your code (Prettier, ESLint, or Black depending on language)
* Use async/await for API calls
* Avoid hardcoded dialect replies — use the localization layer
* Keep error handling clean and friendly

---

## 🛡️ Code of Conduct

Be kind. Respect others. Uplift the mission.
TanimBuddy is a community-first project — built with farmers in mind.

---

## 🙏 Thank You

Your contribution helps bring modern agriculture to the fingertips of farmers who need it most — without apps, internet, or barriers. Salamat!

---

[← Back to Wiki Home](https://github.com/siratimlabs/tanimbuddy/wiki)

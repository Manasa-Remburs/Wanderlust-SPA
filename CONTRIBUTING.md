# 🤝 Contributing to Wanderlust

Thanks for helping improve Wanderlust! This guide walks you through everything, from running the project to getting your first Pull Request merged. New to open source? You're in the right place.

## 📋 Table of Contents

1. [Before You Start](#-before-you-start)
2. [Set Up the Project](#-set-up-the-project)
3. [Pick an Issue](#-pick-an-issue)
4. [Make Your Changes](#-make-your-changes)
5. [Submit a Pull Request](#-submit-a-pull-request)
6. [Code Style Guidelines](#-code-style-guidelines)
7. [Getting Help](#-getting-help)
8. [Code of Conduct](#-code-of-conduct)

---

## ✅ Before You Start

You'll need:

- A [GitHub account](https://github.com/signup)
- [Git](https://git-scm.com/downloads) installed
- [Node.js](https://nodejs.org/) 18 or higher (this also installs `npm`)
- A code editor such as [VS Code](https://code.visualstudio.com/)

Check your setup:

```bash
node -v
npm -v
git --version
```

---

## 🚀 Set Up the Project

**1. Fork the repository**
Click the **Fork** button at the top right of the repo page. This creates your own copy.

**2. Clone your fork**

```bash
git clone https://github.com/<your-username>/Wanderlust-SPA.git
cd Wanderlust-SPA
```

**3. Add the original repo as `upstream`** (so you can stay up to date)

```bash
git remote add upstream https://github.com/Saiprkash/Wanderlust-SPA.git
```

**4. Install dependencies and start the app**

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000). If you see the Wanderlust homepage, you're ready. 🎉

> **Stuck on setup?** Open an issue with the label `help wanted` and include your error message and Node version.

---

## 🎯 Pick an Issue

1. Go to the **Issues** tab.
2. Choose one that matches your comfort level:

| Label | Meaning |
|-------|---------|
| `easy` | Great for beginners. Small, well-defined changes. |
| `medium` | Needs some React knowledge (state, props, components). |
| `hard` | Larger features or integrations. |

3. **Comment on the issue** saying you'd like to work on it, for example: *"I'd like to work on this!"*
4. Wait for a maintainer to **assign it to you** before you start.

**Please:**
- Work on **one issue at a time**.
- Don't take an issue that's already assigned.
- If you can't finish, let us know so someone else can pick it up. No worries at all!

---

## 🛠️ Make Your Changes

**1. Sync with the latest code**

```bash
git checkout main
git pull upstream main
```

**2. Create a new branch** with a short, descriptive name

```bash
git checkout -b feature/search-clear-button
```

Branch naming ideas:
- `feature/<short-description>`, for new features
- `fix/<short-description>`, for bug fixes
- `docs/<short-description>`, for documentation changes

**3. Write your code**, then test it in the browser. Check that:
- The app still runs with no errors in the terminal or browser console
- Your change works on both desktop and mobile screen sizes
- Existing features (search, cards, navigation) still work

**4. Run the tests and build** (if your issue touches logic)

```bash
npm test
npm run build
```

**5. Commit your work** with a clear message

```bash
git add .
git commit -m "Add clear button to search bar"
```

Good commit messages are short and say what changed:
- ✅ `Add no-results message to search`
- ✅ `Fix card image stretching on mobile`
- ❌ `changes`
- ❌ `fixed stuff`

**6. Push to your fork**

```bash
git push origin feature/search-clear-button
```

---

## 📬 Submit a Pull Request

1. Go to your fork on GitHub and click **Compare & pull request**.
2. Set the title to something clear, such as `Add clear button to search bar`.
3. In the description, include:
   - What you changed and why
   - `Closes #<issue-number>` (this links and auto-closes the issue)
   - A **screenshot or short screen recording** for any visual change
   - A checklist of the issue's acceptance criteria, ticked off

**PR template you can copy:**

```md
## What does this PR do?
<!-- Short summary of your change -->

## Related issue
Closes #

## Acceptance criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Screenshots (if UI changes)
<!-- Drag and drop images here -->

## Checklist
- [ ] I ran the app locally and tested my changes
- [ ] My code follows the project's style guidelines
- [ ] I only changed what the issue asked for
```

4. Click **Create pull request**.

### What happens next?

- A maintainer will review your PR, usually within a day or two during the event.
- You may get **feedback or requested changes**. This is normal and part of the process, not a rejection!
- To update your PR, just push more commits to the same branch. It updates automatically.
- Once approved, a maintainer will merge it. 🎉

---

## 🎨 Code Style Guidelines

Keep the code consistent and easy to read:

- **Components:** use functional components and hooks (`useState`, etc.). Name component files in `PascalCase` (e.g. `DestinationCard.js`).
- **Variables and functions:** use `camelCase` with meaningful names (`filteredDestinations`, not `x`).
- **Indentation:** 2 spaces.
- **Quotes and semicolons:** follow whatever the surrounding code uses.
- **CSS:** use clear class names (`.destination-card`, `.search-bar`) and avoid inline styles when a class works.
- **Keep it focused:** make small changes that solve the issue. Avoid reformatting unrelated files, since it makes reviews harder.
- **Comments:** add a short comment only where the logic isn't obvious.
- **No unused code:** remove stray `console.log` statements and commented-out blocks before committing.

---

## 💡 Other Ways to Contribute

Not ready to code? You can still help:

- 🐛 **Report bugs:** open an issue with steps to reproduce, what you expected, and screenshots.
- 💭 **Suggest features:** open an issue describing the idea and why it would help.
- 📝 **Improve docs:** fix typos or clarify the README.
- 🔍 **Review PRs:** try out someone's branch and leave friendly feedback.

---

## 🙋 Getting Help

- **Ask in the issue:** comment on the issue you're working on. Others may be stuck on the same thing.
- **Ask the maintainer:** tag **@Saiprkash** in your issue or PR.
- **During the event:** reach out to the maintainer team on the club's event channel.

There are no silly questions. Everyone starts somewhere!

---

## 📜 Code of Conduct

We want this to be a welcoming space for everyone. By participating, you agree to:

- Be respectful and kind in all interactions
- Welcome beginners and be patient with questions
- Give and accept constructive feedback gracefully
- Not harass, insult, or discriminate against anyone

If someone's behavior makes you uncomfortable, please tell a maintainer privately.

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the same license as this project (see [LICENSE](./LICENSE)).

---

Happy coding, and thank you for contributing to Wanderlust! 🌍✨

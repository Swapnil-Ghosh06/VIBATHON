# 🔗 LinkSnap — URL Shortener & Analytics

> A sleek, fully client-side URL shortener with user authentication, click analytics, and link management — all in a single HTML file. No server required.

![HTML](https://img.shields.io/badge/HTML-5-orange?style=flat-square&logo=html5)
![CSS](https://img.shields.io/badge/CSS-3-blue?style=flat-square&logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=flat-square&logo=javascript)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat-square)

---

## ✨ Features

- **URL Shortening** — Paste any valid `http://` or `https://` URL to generate a short link instantly
- **User Authentication** — Register and log in with a username and password (stored in `localStorage`)
- **Click Analytics** — Track total clicks and last accessed time for every link
- **Click Limits** — Optionally set a max click count; the link auto-expires once reached
- **Enable / Disable Links** — Pause and resume any short link at any time
- **Edit Destination** — Update the destination URL of any existing short link
- **Copy to Clipboard** — One-click copy for every shortened URL
- **Hash-based Routing** — Links use URL fragments (`#/XXXXXX`) so everything works without a backend
- **Custom Cursor** — Animated glow cursor with interactive state changes
- **Glassmorphism UI** — Dark-themed, frosted-glass aesthetic with smooth animations
- **Fully Responsive** — Works on mobile and desktop

---

## 🚀 Getting Started

Since LinkSnap is a single HTML file with zero external dependencies (except Google Fonts), setup is trivial.

### Option 1 — Open Locally

```bash
# Clone the repository
git clone https://github.com/your-username/linksnap.git

# Open the file in your browser
open index.html
```

### Option 2 — Deploy to GitHub Pages

1. Push the repository to GitHub
2. Go to **Settings → Pages**
3. Set the source branch to `main` and folder to `/ (root)`
4. Your app will be live at `https://your-username.github.io/linksnap/`

### Option 3 — Any Static Host

Drop `index.html` onto any static hosting service (Netlify, Vercel, Cloudflare Pages, etc.) and it works out of the box.

---

## 🧭 How It Works

### Authentication
- On first visit, users are shown a **Login / Register** screen
- Credentials are stored in `localStorage` under the key `linkSnap_users`
- Sessions are persisted via both `sessionStorage` and `localStorage`

> ⚠️ **Note:** Passwords are stored in plain text in `localStorage`. This is fine for personal/demo use, but **not recommended for production** without adding hashing (e.g., `bcrypt` via a backend).

### Link Shortening
- A random 6-character alphanumeric code is generated for each link
- Short URLs use the format: `https://your-domain.com/index.html#/XXXXXX`
- Links and their metadata are saved to `localStorage` per user

### Redirection
- When a user visits a short URL (hash route), the router scans all users' links for a match
- If found, it validates status (active/inactive) and click limits before redirecting
- Click count and last-accessed timestamp are updated on every valid visit

---

## 📊 Dashboard

The dashboard displays a table with the following columns for each link:

| Column | Description |
|---|---|
| Original URL | The destination URL (truncated with tooltip) |
| Short Link | The generated short URL (clickable) |
| Clicks | Total number of times the link was visited |
| Limit | Max allowed clicks (`∞` if none set) |
| Status | Active or Inactive badge |
| Created | Date and time the link was created |
| Last Accessed | Date and time of the most recent click |
| Actions | Copy, Edit, Enable/Disable buttons |

---

## 🗂️ Project Structure

```
linksnap/
└── index.html      # Entire app — HTML, CSS, and JS in one file
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, glassmorphism, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Routing | URL Hash (`window.location.hash`) |
| Storage | `localStorage` / `sessionStorage` |
| Fonts | Google Fonts — Inter, Outfit |

---

## ⚙️ Configuration

No build step or config file is needed. However, a few things are worth knowing:

- **Short code length:** The default is 6 characters. Change the loop count in `generateShortCode()` to adjust.
- **Redirect delay:** Set to `300ms` by default. Modify the `setTimeout` value in the router.
- **Background video:** The app supports a `<video class="bg-video">` element. Add a video source to enable the animated background.

---

## 🔒 Security Considerations

- All data lives in the user's own browser — nothing is sent to any server
- Passwords are stored as plain text — avoid using real/sensitive passwords
- Short codes are randomly generated but not cryptographically secure
- This project is intended for **personal, demo, or learning purposes**

---

## 🌐 Browser Support

Works in all modern browsers that support:
- `localStorage` / `sessionStorage`
- CSS custom properties
- `navigator.clipboard` API
- ES6+ JavaScript

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙌 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

*Made with ❤️ — no servers were harmed in the making of this app.*

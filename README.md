# FormSense — Responsive Desktop & Mobile Prototype

## Automatic Responsive Breakpoint (`768px`)
Opening the root `index.html` automatically adapts to the device:
- **Width `> 768px` (Laptop / PC):** Loads the full **Desktop Prototype** (`Today`, `Live coach`, `Nutrition`, `Progress`).
- **Width `<= 768px` (Phone / Narrow Window):** Loads the full-screen **Mobile App** (`Welcome`, `Today`, `Plans`, `Live Coach`, `Logs`, `Diet`, `Awards`) with the floating bottom nav bar.
- You can also open `/desktop/` or `/mobile/` directly if you want to force a specific view.

## Deploy on GitHub Pages (1 Link for Both PC & Mobile)
1. Create a new public repository on GitHub (e.g., `formsense`).
2. Upload the contents of `formsense-app/` (making sure `index.html` is in the repository root).
3. Go to **Settings → Pages → Build and deployment → Branch: `main` / `/ (root)` → Save**.
4. Open your live `https://<username>.github.io/formsense/` link on any laptop or phone (and tap **Add to Home Screen** on mobile to install it as a standalone app).

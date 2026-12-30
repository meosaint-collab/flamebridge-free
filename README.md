flamebridge the independant assistant
Guiding users across apps and windows with custom permission control's
## Run Locally
#key features
* **Customizable Window Navigation:** Retain full control by selecting which specific applications the assistant is authorized to manage.
* **Low-Risk Auto-Sync:** Seamlessly integrates with standard tools without compromising your security.
* **Mandatory Security Prompts:** Requires PIN or biometric verification before executing sensitive actions, like financial decisions.
Because browsers block microphone access on plain `http://` pages, run the project over `localhost` or HTTPS:

1. Open a terminal in your project folder.
2. Start a local server (pick one):
   - **Node:** `npx serve .`
   - **Python:** `python -m http.server 8080`
3. Open the printed `http://localhost:...` URL in Chrome and allow microphone access when prompted.
4. Open DevTools (**F12** -> **Console**) to verify there are no `NotAllowedError`, `network`, or `no-speech` errors.

## Deploy to GitHub Pages
1. Push your latest files (including `index.html`, scripts, and `README.md`) to your main branch (`main` or `master`).
2. On GitHub, open your repository and go to **Settings** -> **Pages**.
3. Under **Build and deployment** -> **Source**, choose **Deploy from a branch**.
4. Select your branch (e.g., `main`) and folder (`/ (root)`), then click **Save**.
5. Wait for the deployment check to finish, then open `https://meosaint-collab.github.io/flamebridge-free/`.
6. Test the voice button once on the live `https://` URL and confirm the Chrome mic icon appears in the address bar.
## Cross-Device Control (Draft)

Tracking in Issue #1:
- Per-extension allowlists (auto-sync for low-risk tools; PIN/biometric prompt for sensitive ones).
- Short-lived session leases and one-tap revocation when a device leaves the network.
- Open decision: local LAN pairing vs. account-mediated sync + short-lived PIN tokens.

# Other services involved

| Service | What it does for Raven | What it sees |
|---|---|---|
| **Your school's StudentVUE** (by Edupoint) | Source of grades and attendance | Raven's server logging in as you, from Raven's address |
| **Google Classroom** | Source of classes and coursework, through your own Apps Script | The script runs in your Google account |
| **Google Drive / Apps Script API** | Raven's service account writes the code into your script and checks that it hasn't been changed | Only the script you share with it |
| **Google reCAPTCHA** | Bot protection on the signup page only | What Google's reCAPTCHA normally collects on that page |
| **Minga** | FlexTime sign-up | Raven's server logging in as you |
| **Vercel** | Hosts the website's files | Requests for the app's files. Your data doesn't go through it |
| **Cloudflare** | Network and HTTPS in front of Raven's server | Traffic to Raven's server passes through it |
| **Push services** (Google, Mozilla, Apple) | Delivering notifications to your browser | That a notification was sent. Message contents are encrypted for your browser |

Raven doesn't use ads, analytics or tracking scripts, and doesn't sell or share your data. Fonts are served by Raven itself, not by a font service.

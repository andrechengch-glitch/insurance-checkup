# Pre-Quotation Needs Checkup (GitHub Pages)

One permanent, zero-cost mobile page you can send to any prospect or client **before** quoting in HLA.

- **Zero client data stored online:** Everything stays in the client's phone browser until they tap **Send to Andre on WhatsApp**.
- **Bilingual:** Built-in `EN | 中文` toggle.
- **HLA-aligned options:** Purpose (New / Top-up / Review), Age / Gender / Smoker / Budget, multi-select Protection (Power CI / 180 CI, to age 70/80/100), Medical Card (MediStarter RM 180, MSIII 200/300/500, RM 2.5k/5k/20k deductible, MediCash Relief), Savings/Education, and Retirement.

## How to put it live on GitHub Pages (one-time)
1. *(Optional)* Open `index.html` and set your WhatsApp number on line 115:
   ```js
   const WHATSAPP_NUMBER = '60123456789';
   ```
   *(If left empty `''`, WhatsApp still opens with the pre-filled summary so the client just picks your chat.)*
2. Upload `index.html` into your GitHub Pages repo (e.g. `checkup/index.html`), then share `https://<your-username>.github.io/checkup/` on WhatsApp.

LARELECTRA V17 — Firebase-connected package

1) In Firebase Console > Authentication > Sign-in method, enable Email/Password.
2) Create a Firestore database. Open Rules and paste firestore.rules. Publish.
3) Enable Firebase Storage. Open its Rules and paste storage.rules. Publish.
4) Authentication > Settings > Authorized domains: add your GitHub Pages host, e.g. YOURNAME.github.io (and custom domain if used).
5) Upload larelectra_firebase_v17.html as index.html to the GitHub Pages repository root. Keep the two image assets alongside it.
6) Register/login using parsaxgamer65@gmail.com to claim the owner account, then click the email verification link. Owner writes are blocked until verified. Do not put any password in source code.
7) All visitors can read public product listings. Only the verified owner email can create/update/delete products. User carts and orders are scoped by Firebase UID.

IMPORTANT LIMITATIONS / CHECKS
- This is a front-end Firebase integration, not a payment gateway. Checkout remains a request/demo flow, not a real paid order.
- Current product admin writes sync to Firestore; images are uploaded to Storage.
- The existing admin analytics UI is still based partly on local legacy counters; it is not a full cross-device analytics dashboard.
- Firebase API key in web config is intended to be public; security comes from Authentication + Firestore/Storage Rules.
- Never use test-mode / allow-all rules.
- For a real shop, add server-side order validation, inventory transactions, anti-abuse controls and a payment provider before accepting money.

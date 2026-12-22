DEPLOY

Upload: app.py and requirements.txt (same folder).
Install command: pip install -r requirements.txt
Start command:   python app.py

Settings: add environment variables in the hosting panel, or create a
file named .env next to app.py:

API_KEY=your_ucbot_key
ADMIN_PASSWORD=long_random_password_10_or_more

Port: the app reads PORT or SERVER_PORT, otherwise uses 8080.
If your host gives you a port number, add PORT=thatnumber to .env.
Open the link with that port, for example http://your-ip:thatnumber
(use https if your host offers it, so the password is protected).

Never share .env or put it on GitHub.
Admin: small "admin" word at the bottom of the page.
Blank page: check the console log for errors.

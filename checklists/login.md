# Checklist — Login

| # | Check | Result |
|---|---|---|
| 1 | Login with valid username and password opens the Products page | ✅ Pass |
| 2 | Password field masks the input | ✅ Pass |
| 3 | Login by pressing **Enter** in the password field | ✅ Pass |
| 4 | Empty username → "Username is required" | ✅ Pass |
| 5 | Empty password → "Password is required" | ✅ Pass |
| 6 | Wrong password → "Username and password do not match any user in this service" | ✅ Pass |
| 7 | Error message does not reveal whether the username exists | ✅ Pass |
| 8 | Locked user → "Sorry, this user has been locked out." | ✅ Pass |
| 9 | Error can be closed with the ✖ button, red field highlight disappears | ✅ Pass |
| 10 | Username with leading / trailing spaces | ⚠️ Rejected — spaces are not trimmed (UX note) |
| 11 | Username is case-sensitive (`Standard_User`) | ✅ Pass, rejected |
| 12 | Very long input (256+ chars) does not break the layout | ✅ Pass |
| 13 | SQL / script injection string in username is handled as plain text | ✅ Pass |
| 14 | Opening `/inventory.html` without login shows an error and stays on login | ✅ Pass |
| 15 | After logout, browser **Back** does not show the products page | ✅ Pass |
| 16 | Session is kept after page reload | ✅ Pass |
| 17 | `performance_glitch_user` logs in, but with a noticeable delay (~5 s) | ⚠️ Performance issue |
| 18 | Layout is correct on mobile width (390 px) | ✅ Pass |

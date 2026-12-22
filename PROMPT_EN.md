# Prompt (English)

Open your project in an AI coding tool, then copy everything in the box and send it.

```text
Check the security of this project before I open it to users.

Rules for you:
- Never print a secret, or part of one. Give only the file, line and kind of key.
- Test only this project, locally or on a test copy. Never production or anyone else's system.
- Ask me before deleting data, rewriting Git history, revoking keys or changing production.
- Never weaken a check or a test to make something pass.
- If you cannot check something, say so. Do not guess, and do not promise 100% security.

First read the project and tell me in a few lines what it is and where the risks are.
Then check these 40 points:
1. Sign-in is checked on the server for every private route
2. Passwords are stored as salted hashes (Argon2id, scrypt or bcrypt)
3. The admin right is checked on the server on every call
4. Sessions expire; cookies are HttpOnly, Secure and SameSite
5. Password-reset links expire and work once
6. Rate limits on sign-in, sign-up, reset and costly actions
7. No API key reaches the web page, app, logs or answers
8. Environment variables are checked, with no secret defaults
9. No private files in public folders, commits or builds
10. No leaked keys in the Git history
11. Leaked keys are listed for me to revoke and replace
12. Users can only read and change their own data
13. Every database query is parameterized
14. Input is validated on the server
15. Uploads are limited in size and checked by content
16. Prices and payments are verified on the server; webhooks check signatures
17. HTTPS is required
18. Text from users and AI cannot run as code (XSS)
19. Cookie-based requests are protected against CSRF
20. CORS allows only the origins that are needed
21. Security headers are set
22. Debug mode and detailed errors are off in production
23. Unusual events and admin actions are logged without secrets
24. Packages with known vulnerabilities are updated
25. Unused packages are removed
26. The whole system is reviewed, not only single files
27. Every fix is tested by trying the attack
28. User text cannot build shell commands, file paths or templates, and unsafe deserialization is not used
29. The server refuses internal addresses when it opens a link from a user (SSRF)
30. Users cannot set or read hidden fields such as role or price
31. One-time actions stay one-time when sent many times at once
32. Redirect addresses are limited, and outside sign-in (OAuth) checks state and uses PKCE
33. Two-step sign-in is on for admins and for my code, hosting, domain and payment accounts
34. Request size, page size and running time have limits
35. Text the app's AI reads cannot make it break rules, and its risky actions need approval
36. AI use has cost limits, and no secrets are sent to the AI provider
37. New packages are real and intended, versions are locked, and build systems keep secrets safe
38. Databases and file storage are not public, and accounts have the least rights needed
39. Only needed personal data is kept, protected, and can be deleted
40. A backup restore has been tried, alerts reach someone, and there is a plan for a leak

Show me what you found, most dangerous first. Then fix the safe ones, test each fix, and run the
project's own tests. End with a table of the 40 points: passed, fixed, needs me, not relevant or
not checked, each with one line of evidence. Then list what I must do myself, step by step.
Use plain words.
```

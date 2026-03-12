If something does not work as expected:

- Go to **Settings → System → Logs** and filter for `navimow`.
- Check whether there are any error messages during:
  - OAuth login / authorization
  - Device discovery
  - Command execution (start/pause/dock/resume)

Common things to verify:

- Your Home Assistant host has internet access.
- Your Navimow account logs in successfully in the official app.
- Your mower is online in the Navimow app.

If the issue persists, please open an issue on GitHub and include relevant log snippets and a short description of what you tried:

- `https://github.com/segwaynavimow/NavimowHA/issues`

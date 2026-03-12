## Authorize Navimow in Home Assistant

1. Go to **Settings → Devices & Services → Add Integration**.
2. Search for **Navimow** and select it.
3. Home Assistant will open the **official Navimow login page** in your browser.
4. Log in with your existing Navimow account credentials.
5. After successful login, approve access if prompted.
6. You will be redirected back to Home Assistant, and the integration will complete setup.

If login fails, check that:

- The URL is the official Navimow login page.
- Your credentials work in the official Navimow app.
- Your Home Assistant instance has internet access.

## First sync and entities

Once authorization succeeds, the integration will:

- Discover your Navimow mower(s) from the cloud.
- Create entities in Home Assistant for each mower.

At minimum, you should see:

- A **`lawn_mower` entity** per device (for control).
- A **battery `sensor`** per device (for battery level).

You can find these under:

- **Settings → Devices & Services → Navimow → Devices**  
  Then click into a device to see the entities.
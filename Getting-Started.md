# Getting Started with the Navimow integration for Home Assistant

This guide walks you through installing the Navimow integration in Home Assistant, authorizing your Navimow account, and performing your first basic actions.

When Home Assistant redirects you to the official Navimow login page, simply follow the on-screen instructions to sign in with your Navimow account and your mowers will be synced.

---

## 1. Prerequisites

- A running **Home Assistant** instance (minimum version **2026.1.0** is recommended).
- Access to **HACS (Home Assistant Community Store)**.
- A working **Navimow account** that you use in the official Navimow app.
- Your mower is already added to your Navimow account and online.

---

## 2. Install the Navimow integration via HACS

1. In Home Assistant, open **HACS → Integrations**.
2. Click the **⋮** menu (top-right) and choose **Custom repositories**.
3. In **Repository**, enter:
   - `https://github.com/segwaynavimow/NavimowHA`
4. Set **Category** to **Integration** and click **Add**.
5. Back in HACS, search for **Navimow** and install the integration.
6. Restart Home Assistant after the installation completes.

---

## 3. Authorize Navimow in Home Assistant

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

---

## 4. First sync and entities

Once authorization succeeds, the integration will:

- Discover your Navimow mower(s) from the cloud.
- Create entities in Home Assistant for each mower.

At minimum, you should see:

- A **`lawn_mower` entity** per device (for control).
- A **battery `sensor`** per device (for battery level).

You can find these under:

- **Settings → Devices & Services → Navimow → Devices**  
  Then click into a device to see the entities.

---

## 5. Basic control actions

From the `lawn_mower` entity, you can:

- **Start** mowing
- **Pause** mowing
- **Dock** (return to charging station)
- **Resume** mowing

Try the following to verify everything works:

1. From the entity or device page, trigger **Start** and confirm the mower begins moving.
2. Trigger **Pause** and check that the mower pauses.
3. Trigger **Dock** and confirm the mower returns to its charging station.

The battery sensor should update as the mower operates and charges.

---

## 6. Troubleshooting basics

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

---

## 7. Next steps

Once the basic setup is working, you can:

- Add **automations** in Home Assistant (for example, start mowing at scheduled times or based on weather conditions).
- Create **dashboards** that show mower status and battery level.

Additional guides and advanced topics (MQTT behavior, diagnostics, etc.) will be added to the NavimowHA wiki over time.


## Prerequisites

- A running **Home Assistant** instance (minimum version **2026.1.0** is recommended).
- Access to **HACS (Home Assistant Community Store)**.
- A working **Navimow account** that you use in the official Navimow app.
- Your mower is already added to your Navimow account and online.

## Install the Navimow integration via HACS

1. In Home Assistant, open **HACS → Integrations**.
2. Click the **⋮** menu (top-right) and choose **Custom repositories**.
3. In **Repository**, enter:
   - `https://github.com/segwaynavimow/NavimowHA`
4. Set **Category** to **Integration** and click **Add**.
5. Back in HACS, search for **Navimow** and install the integration.
6. Restart Home Assistant after the installation completes.
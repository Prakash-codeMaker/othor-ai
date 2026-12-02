# SPDX-License-Identifier: Apache-2.0

# Othor AI in GitHub Codespaces

This optional setup runs the demo in a remote Codespace. It does not install Docker,
Python dependencies, database images, or the repository on your local computer.

1. Open the fork's `prakash/codespaces-quickstart` branch and create a Codespace.
2. Wait for the browser-based VS Code window and Docker-in-Docker feature to finish starting.
3. In the terminal, run:

   ```bash
   make doctor
   make demo CURRENCY=INR
   ```

4. Open the forwarded port 8000 link. The demo prints a one-time sign-in URL using the
   Codespaces HTTPS hostname. Open it within 15 minutes, then open the Morning Brief.
5. Port 8026 is the Mailpit inbox if the demo login flow needs email fallback.

The Codespace is remote. Stop it from the Codespaces menu when finished, and delete it
after collecting the snag log and screenshot. Check GitHub Settings > Billing > Codespaces
before creating it; do not enable paid overages for this exercise.

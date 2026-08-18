# Screenshot Evidence

This folder contains selected screenshots from the Windows Authentication Attack Detection & Incident Response Lab.

## Annotated evidence

1. `01-wazuh-session-logoff-4634-annotated.png`
   - Wazuh Event 4634 (Windows user logoff).
   - Used to demonstrate session correlation.

2. `02-wazuh-failed-logon-4625-annotated.png`
   - Wazuh Event 4625.
   - Rule 60122, level 5.
   - Shows a failed authentication event.

3. `03-wazuh-three-failures-account-lockout-annotated.png`
   - Strongest attack-sequence screenshot.
   - Shows three 4625 failures followed by 4740 account lockout.
   - Wazuh raises the lockout event to level 9.

The `originals/` subfolder preserves the unmodified screenshots.

> Note: These screenshots are lab evidence. They should be referenced in the final README and incident report with concise analyst interpretation rather than treated as standalone proof of every incident detail.

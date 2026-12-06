# Login-Retry (lokaler Patch 0.0.13)

Nicht von TA2k – nur in diesem Workspace.

## Verhalten

1. App2-Login: Timeout **25 s** (statt ~120 s auf 504 warten).
2. Bis zu **6 Versuche** bei 502/503/504/Timeout, Pause 20–90 s.
3. **IoT-Key nur mit Token** (kein 401 „please login“).
4. Wenn app2 weiter tot: **community-api.govee.com/os/v1/login**.
5. Wenn immer noch unvollständig: **erneuter Versuch nach 10 Min** im laufenden Adapter.

## Installation auf ioBroker (nach Freigabe)

Von einem GitHub-Fork oder lokalem Clone:

```text
iobroker url <github-user>/ioBroker.govee-app
```

Instanz-Einstellungen (E-Mail/Passwort) bleiben.

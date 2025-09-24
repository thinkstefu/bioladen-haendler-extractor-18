# bioladen*/Weiling Händler-Extractor — v3.4.3 (GET + robust form fallback)

**Fix:** Wenn GET-URL keine echten Suchergebnisse zeigt, wird das **Formular** (ZIP+Radius) automatisch ausgefüllt und der **Finden**-Button (a/button/role=button) geklickt. Danach Auto-Scroll, dann DETAILS+Fallback-Parsing.

**Run-Input**
```json
{ "radiusKm": 50, "delayMsBetweenZips": 15 }
```

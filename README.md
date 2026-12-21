# evcc optimizer als Home Assistant App

Experimenteller Fork von [thecem/hassio-evopt](https://github.com/thecem/hassio-evopt).
Die App startet das offizielle Image [evcc/optimizer](https://hub.docker.com/r/evcc/optimizer)
lokal. Der Optimizer und seine Anbindung an evcc sind experimentell.

Die App verwendet den festen Image-Tag
`4ff48e6ffb7115bccffeaa47c1ccf37b11da7d01` und dessen Digest. Dieser Stand
unterstützt die Berücksichtigung von Prognoseunsicherheit. Es ist kein
nummerierter Optimizer-Release; die App-Versionsnummer ist unabhängig davon.
Home Assistant baut die App bei Installation und Updates auf dem Gerät.
Ein neuer Image-Stand muss geprüft und manuell in `evopt/Dockerfile`
eingetragen werden; für ein App-Update muss auch die Versionsnummer in
`evopt/config.yaml` erhöht werden. Es gibt keine automatische Image-Pflege.

## Installation

1. In Home Assistant unter **Einstellungen → Apps → App installieren →
   Menü → Repositorys** `https://github.com/pr0vieh/hassio-evopt` hinzufügen.
2. **evcc optimizer (experimental)** installieren und starten. Optional den
   Watchdog aktivieren.
3. In der Konfiguration der evcc-App die Option `OPTIMIZER_URI` auf
   `http://localhost:7050` setzen und evcc neu starten.
4. Unter **Konfiguration → Experimentell** und **Optimizer** in evcc die
   gewünschten Funktionen prüfen.

Die App verwendet das Host-Netzwerk und Port 7050. Andere Optimizer-Dienste
auf diesem Port müssen vorher gestoppt werden. Bei einem Wechsel von einer
anderen App auch deren automatischen Start ausschalten. Der API-Port ist im
lokalen Netzwerk erreichbar und sollte nicht ins Internet freigegeben werden.

Je nach evcc-Einstellung kann der Optimizer die Hausbatterie und Ladepunkte
automatisch steuern. Die vorhandenen Einstellungen und Ladepläne vor und
nach einem Wechsel überprüfen.

## Betrieb

Der Health-Endpunkt lautet `http://localhost:7050/optimize/health`. Ein
erfolgreicher Health-Check bestätigt die Erreichbarkeit, nicht die Qualität
oder Vollständigkeit eines Ladeplans. Ergebnisse und Protokolle in evcc prüfen.

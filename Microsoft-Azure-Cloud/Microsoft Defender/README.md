## Inhaltsverzeichnis

1. [Microsoft Defender XDR](#microsoft-defender-xdr)
2. [Defense Evasion](#defense-evasion)
   - [Analyse eines Defender Antivirus Alerts](#analyse-eines-defender-antivirus-alerts)
   - [Analyse der Alert Timeline](#analyse-der-alert-timeline)
   - [Mögliche Gegenmassnahmen](#mögliche-gegenmassnahmen)

# Microsoft Defender XDR

Microsoft Defender XDR (Extended Detection and Response) ist eine Sicherheitsplattform von Microsoft, die Bedrohungen auf Endgeräten, Benutzerkonten, E-Mails und Cloud-Anwendungen erkennt und untersucht. Die Plattform verknüpft sicherheitsrelevante Ereignisse und stellt diese als Alerts und Incidents dar, damit mögliche Angriffe besser nachvollzogen werden können. SOC-Analysten können damit verdächtige Aktivitäten analysieren und gezielte Massnahmen ergreifen, um Angriffe einzudämmen.

## Defense Evasion

Defense Evasion ist eine Taktik aus dem MITRE-ATT&CK-Framework, bei der Angreifer versuchen, Sicherheitsmechanismen zu umgehen oder zu deaktivieren. Das Ziel ist es, möglichst unentdeckt zu bleiben, damit weitere Angriffsaktivitäten durchgeführt werden können. Dazu gehört beispielsweise das Deaktivieren von Antivirus-Funktionen, das Manipulieren von Sicherheitseinstellungen oder das Verschleiern von Prozessen.

### Analyse eines Defender Antivirus Alerts

Im Microsoft Defender XDR Portal wurde der Alert "Attempt to turn off Microsoft Defender Antivirus protection" mit dem Schweregrad High untersucht. Betroffen ist der Windows-11-Client "vm-evil-xdr" mit dem Benutzerkonto "evil-xdr". Im Process Tree sind mehrere PowerShell-Ausführungen ersichtlich, die mit dem Security-Incidents zusammenhängen. Dies deutet darauf hin, dass versucht wurde, Sicherheitseinstellungen mithilfe von PowerShell zu verändern.

<p align="center">
  <img src="images/DefenseEvasion_AlertPage_01.png" width="60%">
  <br>
  <em>Microsoft Defender XDR – Alert Overview</em>
</p>

### Analyse der Alert Timeline

In der Alert Timeline ist ersichtlich, dass der Prozess "powershell_ise.exe" versucht hat, die Defender-Einstellung "DisableAntiSpyware" auf den Wert "1" zu setzen. Dazu wurde der Registry-Pfad "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\DisableAntiSpyware" verändert. Der Vorgang wird der MITRE-ATT&CK-Technik "T1562.001 – Disable or Modify Tools" zugeordnet. Die Angriffshypothese ist, dass ein Angreifer versucht hat, den Virenschutz zu deaktivieren, um weitere schädliche Aktivitäten unentdeckt auszuführen. Der Alert zeigt den Manipulationsversuch, beweist jedoch nicht, dass der Virenschutz tatsächlich deaktiviert wurde.

<p align="center">
  <img src="images/DefenseEvasion_AlertTimeline_02.png" width="60%">
  <br>
  <em>Alert Timeline – Versuch zur Deaktivierung von Microsoft Defender Antivirus</em>
</p>

### Mögliche Gegenmassnahmen

Über das Gerätemenü stehen verschiedene Incident-Response-Massnahmen zur Verfügung, darunter das Sammeln eines Investigation Packages, das Durchführen eines Antivirus-Scans oder das Starten einer Live-Response-Session. Da der Client mit dem Risikolevel High eingestuft wurde, sollte zunächst geprüft werden, ob die Registry-Änderung erfolgreich war und welche weiteren Prozesse ausgeführt wurden. Bei einem bestätigten Angriff könnte das Gerät vom Netzwerk isoliert werden, um eine weitere Ausbreitung zu verhindern. Zusätzlich sollten die betroffenen Benutzerkonten, ausgeführten PowerShell-Befehle und weitere Alerts untersucht werden. In diesem Lab wurden die verfügbaren Massnahmen überprüft, jedoch nicht ausgeführt.

<p align="center">
  <img src="images/DefenseEvasion_Device_03.png" width="60%">
  <br>
  <em>Microsoft Defender XDR – Verfügbare Incident-Response-Massnahmen</em>
</p>

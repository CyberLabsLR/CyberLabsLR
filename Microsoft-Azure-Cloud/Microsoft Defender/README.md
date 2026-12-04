## Inhaltsverzeichnis

1. [Microsoft Defender XDR](#microsoft-defender-xdr)
2. [Defense Evasion](#defense-evasion)
   - [Analyse eines Defender Antivirus Alerts](#analyse-eines-defender-antivirus-alerts)
   - [Analyse der Alert Timeline](#analyse-der-alert-timeline)
   - [Mögliche Gegenmassnahmen](#mögliche-gegenmassnahmen)
3. [Privilege Escalation (UAC Bypass)](#privilege-escalation-uac-bypass)
   - [Analyse des Security Incidents](#analyse-des-security-incidents)
   - [UAC Bypass Alert](#uac-bypass-alert)
   - [Analyse der Beweise](#analyse-der-beweise)
   - [Analyse des Angriffsvorgangs](#analyse-des-angriffsvorgangs)
   - [Mögliche Gegenmassnahmen](#mögliche-gegenmassnahmen-1)
4. [Credential Access – Mimikatz](#credential-access--mimikatz)
   - [Analyse des Mimikatz Alerts](#analyse-des-mimikatz-alerts)
   - [Analyse der betroffenen Entitäten](#analyse-der-betroffenen-entitäten)
   - [Analyse der Alert Timeline](#analyse-der-alert-timeline-1)
   - [Mögliche Gegenmassnahmen](#mögliche-gegenmassnahmen-2)



# Microsoft Defender XDR

Microsoft Defender XDR (Extended Detection and Response) ist eine Sicherheitsplattform von Microsoft, die Bedrohungen auf Endgeräten, Benutzerkonten, E-Mails und Cloud-Anwendungen erkennt und untersucht. Die Plattform verknüpft sicherheitsrelevante Ereignisse und stellt diese als Alerts und Incidents dar, damit mögliche Angriffe besser nachvollzogen werden können. SOC-Analysten können damit verdächtige Aktivitäten analysieren und gezielte Massnahmen ergreifen, um Angriffe einzudämmen.

## Defense Evasion

Defense Evasion ist eine Taktik aus dem MITRE-ATT&CK-Framework, bei der Angreifer versuchen, Sicherheitsmechanismen zu umgehen oder zu deaktivieren. Das Ziel ist es, möglichst unentdeckt zu bleiben, damit weitere Angriffsaktivitäten durchgeführt werden können. Dazu gehört beispielsweise das Deaktivieren von Antivirus-Funktionen, das Manipulieren von Sicherheitseinstellungen oder das Verschleiern von Prozessen.

### Analyse eines Defender Antivirus Alerts

Im Microsoft Defender XDR Portal wurde der Alert "Attempt to turn off Microsoft Defender Antivirus protection" mit dem Schweregrad High untersucht. Betroffen ist der Windows-11-Client "vm-evil-xdr" mit dem Benutzerkonto "evil-xdr". Im Process Tree sind mehrere PowerShell-Ausführungen ersichtlich, die mit dem Security-Incidents zusammenhängen. Dies deutet darauf hin, dass versucht wurde, Sicherheitseinstellungen mithilfe von PowerShell zu verändern.

<p align="center">
  <img src="images/DefenseEvasion_AlertPage_01.png" width="70%">
  <br>
  <em>Alert Overview</em>
</p>

### Analyse der Alert Timeline

In der Alert Timeline ist ersichtlich, dass der Prozess "powershell_ise.exe" versucht hat, die Defender-Einstellung "DisableAntiSpyware" auf den Wert "1" zu setzen. Dazu wurde der Registry-Pfad "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\DisableAntiSpyware" verändert. Der Vorgang wird der MITRE-ATT&CK-Technik "T1562.001 – Disable or Modify Tools" zugeordnet. Die Angriffshypothese ist, dass ein Angreifer versucht hat, den Virenschutz zu deaktivieren, um weitere schädliche Aktivitäten unentdeckt auszuführen. Der Alert zeigt den Manipulationsversuch, beweist jedoch nicht, dass der Virenschutz tatsächlich deaktiviert wurde.

<p align="center">
  <img src="images/DefenseEvasion_AlertTimeline_02.png" width="70%">
  <br>
  <em>Alert Timeline</em>
</p>

### Mögliche Gegenmassnahmen

Über das Gerätemenü stehen verschiedene Incident-Response-Massnahmen zur Verfügung, darunter das Sammeln eines Investigation Packages, das Durchführen eines Antivirus-Scans oder das Starten einer Live-Response-Session. Da der Client mit dem Risikolevel High eingestuft wurde, sollte zunächst geprüft werden, ob die Registry-Änderung erfolgreich war und welche weiteren Prozesse ausgeführt wurden. Bei einem bestätigten Angriff könnte das Gerät vom Netzwerk isoliert werden, um eine weitere Ausbreitung zu verhindern. Zusätzlich sollten die betroffenen Benutzerkonten, ausgeführten PowerShell-Befehle und weitere Alerts untersucht werden. In diesem Lab wurden die verfügbaren Massnahmen überprüft, jedoch nicht ausgeführt.

<p align="center">
  <img src="images/DefenseEvasion_Device_03.png" width="70%">
  <br>
  <em>Incident-Response-Massnahmen</em>
</p>


## Privilege Escalation (UAC Bypass)

Bei Privilege Escalation versucht ein Angreifer, höhere Berechtigungen auf einem System zu erlangen (z.B. Administratorrechte). Beim UAC Bypass wird versucht, die Windows-Benutzerkontensteuerung (User Account Control) zu umgehen, damit Prozesse ohne die übliche Sicherheitsabfrage mit erhöhten Rechten ausgeführt werden können.

### Analyse des Security Incidents

Im Microsoft Defender XDR Portal wurde der Incident "Multi-stage incident involving Privilege escalation on one endpoint (ID 95)" untersucht. Der Incident hat den Schweregrad High und enthält vier Alerts, darunter "UAC bypass was detected". Betroffen ist der Client "vm-evil-xdr".

<p align="center">
  <img src="images/PrivilegeEscalation_Alerts_04.png" width="70%">
  <br>
  <em>Microsoft Defender XDR Incidents</em>
</p>

### UAC Bypass Alert

Der Alert "UAC bypass was detected" hat den Schweregrad Medium und betrifft das Benutzerkonto "vm-evil-xdr\xdrinvestigator". Microsoft Defender hat erkannt, dass ein Prozess versucht hat, eine Aktion auszuführen, die normalerweise eine Bestätigung durch die Benutzerkontensteuerung (UAC) benötigt. Der Angriff ist den MITRE-ATT&CK-Techniken T1112 – Modify Registry und T1548.002 – Bypass User Account Control zuzuordnen.

<p align="center">
  <img src="images/PrivilegeEscalation_UACBypass_05.png" width="70%">
  <br>
  <em>Alert Details</em>
</p>

### Analyse der Beweise 

Unter Evidence werden zwei verdächtige Beweise angezeigt. Ein veränderter Registry-Wert und der Prozess "powershell.exe" mit der PID "3696". Beide wurden von Microsoft Defender als Suspicious eingestuft. Zusätzlich wird der betroffene Client "vm-evil-xdr" mit einem hohen Risiko- und Exposure-Level angezeigt. Diese Hinweise deuten darauf hin, dass PowerShell zur Manipulation der Registry verwendet wurde.

<p align="center">
  <img src="images/PrivilegeEscalation_UACBypass_Evidance_06.png" width="70%">
  <br>
  <em>Evidence</em>
</p>

### Analyse des Angriffsvorgangs

Im Process Tree ist zu sehen, dass "powershell.exe" über eine Remote-Session ausgeführt wurde. Anschliessend wurde der Registry-Pfad "HKCU\Software\Classes\mscfile\shell\open\command" erstellt beziehungsweise verändert und der Standardwert auf "C:\Windows\System32\cmd.exe" gesetzt. Danach wurde über PowerShell "eventvwr.msc" gestartet, um den manipulierten Registry-Eintrag für einen möglichen UAC Bypass auszunutzen. Der Prozess hatte laut Defender bereits ein High Integrity Level, weshalb geprüft werden müsste, ob dadurch tatsächlich zusätzliche Berechtigungen erlangt wurden. 

<p align="center">
  <img src="images/PrivilegeEscalation_UACBypass_ProcessTress_07.png" width="70%">
  <br>
  <em>Process Tree und Registry-Manipulation</em>
</p>

### Mögliche Gegenmassnahmen

Da ein möglicher UAC-Bypass erkannt wurde, sollten zunächst die ausgeführten PowerShell-Befehle und die veränderten Registry-Einträge überprüft werden. Bei einem bestätigten Angriff sollte der betroffene Client isoliert und die manipulierten Registry-Einträge nach Sicherung der Beweise entfernt werden. Zusätzlich sollten die Berechtigungen des betroffenen Benutzerkontos und die Aktivitäten innerhalb der Remote-Session untersucht werden. Um solche Angriffe zu erschweren, sollten Benutzer nach dem Least-Privilege-Prinzip arbeiten, Windows regelmässig aktualisiert und verdächtige Registry-Änderungen überwacht werden.



## Credential Access (Mimikatz)

Bei Credential Access versuchen Angreifer, an Zugangsdaten wie Passwörter, Passwort-Hashes oder Kerberos-Tickets zu gelangen. Damit können sie sich als andere Benutzer ausgeben, weitere Systeme kompromittieren oder ihre Berechtigungen ausweiten. Ein bekanntes Werkzeug dafür ist Mimikatz, mit dem unter anderem Anmeldedaten aus dem Speicher des Windows-Prozesses LSASS (Local Security Authority Subsystem Service) ausgelesen werden können. 

### Analyse des Mimikatz Alerts

Im Microsoft Defender XDR Portal wurde der Alert "Mimikatz credential theft tool" mit dem Schweregrad High untersucht. Betroffen ist der Client "vm-evil-xdr", dessen Risiko ebenfalls als High eingestuft wurde. Der Alert gehört zur Kategorie Credential Access und wurde durch Microsoft Defender for Endpoint erkannt (MITRE-ATT&CK, T1003.001 – OS Credential Dumping: LSASS Memory). In der Alert Chain sind zwei zusammenhängende Mimikatz Erkennungen sichtbar, was auf mehrere Versuche zum Diebstahl von Zugangsdaten hinweist.

<p align="center">
  <img src="images/CredentialAccess_Overview_08.png" width="70%">
  <br>
  <em>Alert Overview</em>
</p>

### Analyse der betroffenen Entitäten

Unter den Alert Details wird der Prozess "powershell_ise.exe" mit der PID 14660 angezeigt, dessen Ausführung von Defender blockiert wurde. Zusätzlich sind die IP-Adresse "86.121.239.219" und das betroffene Gerät "vm-evil-xdr" ersichtlich. Als beteiligter Benutzer wird "xdrinvestigator" aufgeführt. 

<p align="center">
  <img src="images/CredentialAccess_Details_09.png" width="70%">
  <br>
  <em>Alert Details</em>
</p>

### Analyse der Alert Timeline

In der Alert Timeline sind zwei Versuche zu sehen, Zugangsdaten aus dem LSASS-Prozess auszulesen. Beim ersten Versuch wurde über PowerShell ein Mimikatz-Skript geladen und mit "Invoke-Mimikatz -DumpCreds" ausgeführt. Beim zweiten Versuch wurde "rundll32.exe" zusammen mit "comsvcs.dll" verwendet, um über die Funktion "MiniDump" einen Speicherabzug des LSASS-Prozesses zu erstellen. Beide Methoden könnten einem Angreifer ermöglichen, gespeicherte Zugangsdaten oder Passwort-Hashes auszulesen. Microsoft Defender erkannte beide Versuche und verhinderte deren Ausführung.

<p align="center">
  <img src="images/CredentialAccess_AlertTimeline_10.png" width="70%">
  <br>
  <em>Alert Timeline</em>
</p>

### Mögliche Gegenmassnahmen

Da gezielte Versuche zum Auslesen von Zugangsdaten erkannt wurden, sollte der betroffene Client bei Verdacht auf eine aktive Kompromittierung vom Netzwerk isoliert werden. Anschliessend sollte ein vollständiger Antivirus Scan durchgeführt werden, um mögliche Schadsoftware oder verbliebene Mimikatz-Komponenten zu erkennen und zu entfernen. Zusätzlich sollten die beteiligten PowerShell-Prozesse, Benutzerkonten und Netzwerkverbindungen untersucht werden. Falls Zugangsdaten gestohlen worden sein könnten, sollten betroffene Passwörter zurückgesetzt und aktive Sitzungen widerrufen werden. Um solche Angriffe zukünftig zu erschweren, können Schutzmechanismen wie Windows Credential Guard aktiviert und administrative Berechtigungen nach dem Least Privilege Prinzip eingeschränkt werden.

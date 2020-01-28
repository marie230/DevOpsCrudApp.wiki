# Konzept der Semesteraufgabe

Im Folgenden wird das Konzept für die Semesteraufgabe des Moduls DevOps im Masterstudiengang Medieninformatik an der Beuth Hochschule für Technik Berlin erläutert. 
Das Ziel der Aufgabe soll es sein, den gesamten Deploymentprozess einer Anwendung zu demonstrieren. Dies wird über 3 virtuelle Maschinen (VMs), die auf dem Hostsystem ausgeführt werden, realisiert. Alle 3 VMs laufen mit dem Betriebssystem Linux Ubuntu 18.04 LTS. Da der lokale Enwicklungs-PC mit ausreichender Prozessor- und RAM-Leistung ausgestattet ist, können alle 3 VMs gleichzeitig flüssig laufen. Ursprünglich sollte das Monitoring in einer separaten, 4. VM laufen. Da der verwendete Host-PC jedoch nicht 4 VMs gleichzeitig flüssig laufen lassen konnte, wurden letztendlich 3 VMs verwendet.
Nachfolgend werden die Aufgaben der VMs sowie die Technologien, die für den Prozess benötigt werden, beschrieben.

## Struktur Übersicht

In der folgenden Abbildung ist die Struktur des Ablaufs des Deploymentprozesses dargestellt.  
Der genaue Ablauf ist im Abschnitt [Deployment Ablauf](https://github.com/marie230/DevOpsCrudApp/wiki/Konzept#deployment-ablauf) nochmal im Detail beschrieben.

<br>
[[https://github.com/marie230/DevOpsCrudApp/wiki/img/Struktur&Ablauf_new.png|alt=Struktur&Ablauf]]

## Komponenten

### Anwendung

Die für die Aufgabe verwendete Anwendung wird speziell für die Semesteraufgabe entwickelt. Es handelt sich um eine *Web-Anwendung* in der Client-Server Architektur mit dem **MEAN-Stack**. MEAN steht dabei für **MongoDB**, **ExpressJS**, **Angular** und **NodeJS**.  
Der Client, also das Frontend der Applikation, wird mit dem Framework Angular in der Programmiersprache **TypeScript** umgesetzt. Die User Interface-Gestaltung wird mit Angular Material realisiert. 
Der Server, also das Backend der Anwendung, wird mit ExpressJS, ebenfalls in TypeScript, entwickelt. Als Persistenz-Ebene wird die schemalose MongoDB Datenbank verwendet, welche eine schnelle und horizontale Skalierung ermöglicht. NodeJS wird als serverseitige Laufzeitumgebung verwendet.  
Für Unit-Tests werden sowohl für das Frontend als auch für das Backend das in Angular integrierte Test-Framework **Jasmine** verwendet, wobei die Tests über den **Karma** Test Runner ausgeführt werden.
Die Kommunikation zwischen Client und Server wird über eine REST-Schnittstelle realisiert. Daten werden im JSON-Format gesendet und empfangen. Dabei werden Einträge in der MongoDB über CRUD-Operationen verändert und in der Angular-Anwendung angezeigt. Dafür wird ein minimalistisches User Interface umgesetzt, in welchem die über eine Tabelle angezeigten Daten hinzugefügt, bearbeitet und gelöscht werden können.

### Versionsverwaltung

Als Versionsverwaltungs-System wird **GitHub** verwendet, welches kostenlos den Source Code von Projekten hostet. Über GitHub ist der gesamte Entwicklungsprozess der MEAN-Anwendung inklusive sämtlicher Versionen sowie Änderungen am Quelltext jederzeit transparent und anschaulich nachvollziehbar. 

### CI/CD System

Für die Automatisierung wird **Jenkins** verwendet. Jenkins läuft lokal in einer Virtuellen Maschine (VM) von **VirtualBox**, welche über **Vagrant** initial gestartet und provisioniert wird.  
Vagrant vereinfacht und automatisiert als VM‐Management System die komplexen Prozesse der manuellen Installation und Konfiguration und setzt auf das CLI bzw. die API von VirtualBox auf. VirtualBox ist dabei der Virtual Machine Provider für Vagrant.  
Bei einer erfolgreichen Jenkins Pipeline wird das erzeugte Zip-Archiv der Anwendung über **Ansible** in die entsprechende Zielumgebung bereitgestellt und damit transferiert, entpackt sowie gestartet.

### Zielumgebung

Die Zielumgebungen, also die Entwicklungs- und Produktions-Umgebung, liegen jeweils in einer eigenen **VirtualBox** VM. Auch diese VMs werden initial über **Vagrant** provisioniert und gestartet.  
Auf der VM der jeweiligen Zielumgebung sind bereits NodeJS, MongoDB, PM2 und NGINX installiert bzw. konfiguriert. **PM2** wird als Prozess Manager verwendet, um das Backend der Anwendung in der jeweiligen Umgebung als Hintergrundprozess laufen zu lassen. Über PM2 kann somit das Express-Backend der Anwendung gestartet und gemanaget werden.
Das Angular-Frontend und Express-Backend sollen an verschiedenen Orten in einem **NGINX**-Server bedient werden. Daher werden innerhalb eines Serverblocks zwei Standorte erstellt: einer für das Frontend und ein anderer für das Backend. Der erste wird dem absoluten Pfad zum Speicherort der Frontend-Datei zugeordnet. Der zweite erhält einen Proxy-Pass zu dem Port, auf dem das Express-Backend ausgeführt wird und verwendet für den Backend-Standort einen umgekehrten Proxy, damit direkt auf den Port 80 (HTTP) zugegriffen werden kann. Da Webbrowser Anfragen standardmäßig an Port 80 weiterleiten und NGINX auf Port 80 läuft, um Anfragen an die NodeJS-Anwendung weiterzuleiten, kann alles wie erwartet funktionieren.

### Monitoring
Für das Monitoring wird **Prometheus** mit **Grafana** für die Visualisierung verwendet. Über das Express-Backend können damit Daten durch die Metriken von Prometheus über die Zeit überwacht werden, welche in Grafana entsprechend visualisiert werden. Über den Packagemanager npm von NodeJS können die für erforderlichen Abhängigkeiten leicht in die MEAN-Anwendung integriert werden.  
Das Monitoring liegt lokal in in der selben VM wie das CI/CD System vor und wird dadurch, wie oben beschrieben, initial über Vagrant gestartet.

## Deployment Ablauf 

### Setup
Es sollte sichergestellt werden, dass Git, NodeJS, Vagrant, Ansible (für Nicht-Windows-Systeme) sowie Virtual Box auf dem verwendeten PC installiert sind, damit alle Prozesse fehlerfrei ablaufen können. Für Windows-Systeme sollte das Vagrant-Plugin *vagrant-guest_ansible* installiert sein. 
Zudem sollte der Benutzer das GitHub Repository der Anwendung geklont haben und anschließend in einem Branch mit dem Befehl *npm install* die benötigten Abhängigkeiten installieren.  
Die Virtual Box VMs für Jenkins und Monitoring sowie die Entwicklungs- und Produktionsumgebung werden initial über Vagrant gestartet. 

### 1. Änderungen über GitHub in die Entwicklungs- oder Produktionsumgebung pushen
Wird der Source Code verändert, kann dieser für das Bereitstellen in der Entwicklungsumgebung in den *development*-Branch und für das Bereitstellen in der Produktionsumgebung in den *master*-Branch gepusht werden.  

### 2. Build & Test über Jenkins
Sobald eine Änderung im GitHub Repository der Anwendung auftritt, wird diese von Jenkins über ein regelmäßiges Polling zu ebendiesem erkannt. Über das in der gehosteten Anwendung enthaltene Jenkinsfile kann der Automatisierungsprozess mit einer Pipeline gestartet werden.  
Sowohl für den *development*- als auch für den *master*-Branch der Anwendung wird jeweils eine Pipeline erschaffen. In der entsprechenden Pipeline werden die voraussichtlich die Stages *Checkout*, *Install*, *TSLint*, *Test*, *Build*, *Make Zips* und *Deploy* ausgeführt. Ist eine Stage nicht erfolgreich abgeschlossen worden, kann kein Deployment in eine der Zielumgebungen stattfinden. 

### 3. Deployment über Ansible
Bei einem erfolgreichen Durchlauf der jeweiligen Jenkins Pipeline wird die Anwendung in einem Zip-Archiv zusammengepackt und mithilfe von **Ansible** in der entsprechenden Zielumgebung bereitgestellt.
Über das in der Jenkins-Pipeline ausgeführte **Ansible Playbook**, welches sich ebenfalls im Git Repository der Anwendung befindet, verbindet sich Ansible per SSH mit der definierten Zielumgebung (Entwicklung oder Produktion) und konfiguriert diese. Dabei wird u.a. das über Jenkins erstellte Archiv zur Zielumgebung an die dafür definierte Stelle transferiert. Danach wird der bisherige Prozess beendet und der transferierte Code entpackt und ausgeführt.  

### 4. Monitoring mit Prometheus und Grafana
Über Prometheus werden bereits ab dem Schritt "Setup" zeit-basierte Daten über die Anwendung gesammelt und visualisiert über ein Grafana-Dashboard dargestellt.

### Load Balancing
Da das Backend PM2 als Prozessmanager verwendet, wird zum Load Balancing der [Cluster Mode](https://pm2.io/docs/runtime/guide/load-balancing/) von PM2 verwendet. Dieser ermöglicht eine horizontale Skalierung und lässt die Applikation mit 2 Instanzen auf jeder Zielumgebung laufen.

## Gründe für die Technologiewahl
* **Zielumgebungen über VMs statt Server:** Da das Hosten auf Servern mit Kosten oder der Angabe von Kreditkarten verbunden war, wurde sich für die Variante mit VMs entschieden.
* **MEAN-Anwendung:** Da sowohl in der Arbeit als Werkstudentin im Frontend Bereich als auch in der Universität bereits viel Erfahrung mit Angular gesammelt wurde, fiel die Entscheidung auf dieses Framework. Da auch bereits mit dem MEAN-Stack erfolgreich gearbeitet wurde, erwies sich diese Form der Anwendung ebenfalls als geeignet.
* **GitHub:** Die Wahl fiel auf GitHub, da der der kostenlose Studentenaccount verwendetet werden kann und bereits viel Erfahrung mit dem SCM-Tool vorhanden ist.
* **Jenkins:** Auf der Werkstudenten-Arbeitsstelle wird Jenkins als CI/CD Tool verwendet, daher besteht hier die ideale Möglichkeit dafür, die Funktionalitäten von Jenkis selbst zu konfigurieren und besser kennenzulernen.
* **Ansible**: Ansible ist durch die DevOps Vorlesung bekannt. Die Technologie ist durch die einfache Konfiguration besonders nützlich für die Umsetzung mit VMs als Zielumgebung.
* **Virtual Box**: Virtual Box VMs sind bereits aus dem Modul Software Engineering im Masterstudium bekannt, daher kann mit einer bekannten Technologie gearbeitet und das Wissen zu dieser vertieft werden.
* **Vagrant**: Auch Vagrant ist bereits aus dem Modul Software Engineering im Masterstudium bekannt, daher kann auch hier mit einer bekannten Technologie gearbeitet und das Wissen zu dieser vertieft werden.
* **PM2**: Da für das Backend Express verwendet wird, eignet sich PM2 als Prozessmanager bestens zum Starten und Managen von diesem. Zudem können durch PM2 die relevanten Prozesse im Hintergrund ablaufen. Wie bereits oben dargestellt, wird auch der Load Balancer von PM2 für eine horizontale Skalierung und Redundanz verwendet.
* **NGINX**: Auch NGINX ist bereits aus dem Modul Software Engineering im Masterstudium bekannt, daher kann auch hier mit einer bekannten Technologie gearbeitet und das Wissen zu dieser vertieft werden.
* **Prometheus & Grafana**: Über Prometheus & Grafana können Metriken und  zeit-basierte Daten sowie die Performance der Umgebungen optimal dargestellt werden, daher erweist sich dieses Tool für das Monitoring als geeignet.
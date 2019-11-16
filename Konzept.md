# Konzept der Semesteraufgabe

Im Folgenden wird das Konzept für die Semesteraufgabe des Moduls DevOps im Masterstudiengang Medieninformatik an der Beuth Hochschule für Technik Berlin erläutert. 
Das Ziel der Aufgabe soll es sein, den gesamten Deploymentprozess einer Anwendung zu demonstrieren. Dies wird über 2 virtuelle Maschinen (VMs), die auf dem Hostsystem ausgeführt werden, realisiert. Nachfolgend werden die Aufgaben der VMs sowie die Technologien, die für den Prozess benötigt werden, beschrieben.

## Struktur und Aufbau

draw.io svg der Struktur der Anwendung
Architektur der gesamten Infrastruktur


## Anwendung

Die für die Aufgabe verwendete Anwendung wird speziell für die Semesteraufgabe entwickelt und ist unter [https://github.com/marie230/DevOpsCrudApp](https://github.com/marie230/DevOpsCrudApp) erreichbar. Es handelt sich um eine Web-Anwendung in der Client-Server Architektur mit dem MEAN-Stack. MEAN steht dabei für MongoDB, ExpressJS, Angular und NodeJS.  
Der Client, also das Frontend der Applikation, wird mit dem Framework Angular in der Programmiersprache TypeScript umgesetzt. Die User Interface-Gestaltung wird mit Angular Material realisiert.  
Der Server, also das Backend der Anwendung, wird mit ExpressJS, ebenfalls in TypeScript, entwickelt. Als Persistenz-Ebene wird die schemalose MongoDB Datenbank verwendet, welche eine schnelle und horizontale Skalierung ermöglicht. NodeJS wird als serverseitige Laufzeitumgebung verwendet.  
Die Kommunikation zwischen Client und Server wird über eine REST-Schnittstelle realisiert. Daten werden im JSON-Format gesendet und empfangen. Dabei werden Einträge in der MongoDB über CRUD-Operationen verändert und in der Angular-Anwendung angezeigt. Dafür wird ein minimalistisches User Interface umgesetzt, in welchem die über eine Tabelle angezeigten Daten hinzugefügt, bearbeitet und gelöscht werden können.

## Versionsverwaltung

Als System zur Verwaltung von Versionen wird GitHub verwendet, welches kostenlos den Source Code von Projekten hostet. Über GitHub ist der gesamte Entwicklungsprozess der Anwendung inklusive sämtlicher Versionen, Änderungen am Quelltext jederzeit transparent und anschaulich nachvollziehbar. 

## CI/CD System

Für die Automatisierung und die kontinuierliche Integration wird Jenkins verwendet. Sobald eine Änderung im GitHub Repository der Anwendung auftritt, wird diese von Jenkins über ein regelmäßiges Polling zu ebendiesem erkannt. Über das in der gehosteten Anwendung enthaltene Jenkinsfile kann der Automatisierungsprozess mit einer Pipeline gestartet werden.  
Sowohl für den Development- als auch für den Master-Branch der Anwendung wird jeweils eine Pipeline erschaffen. In der entsprechenden Pipeline werden die Stages Checkout, Install, TSLint, Test, Build, Deploy und Done ausgeführt. Einige dieser Stages sind mit Bedingungen verbunden, um das Bereitstellen der Anwendung in der Produktions- (prod) und Entwicklungs- (dev) Umgebung zu ermöglichen. Ist eine Stage nicht erfolgreich abgeschlossen worden, kann kein Deployment in eine der Zielumgebungen stattfinden. Bei einem erfolgreichen Durchlauf der jeweiligen Pipeline wird die Anwendung in einem Zip-Archiv zusammengepackt und mithilfe von Ansible in der entsprechenden Zielumgebung bereitgestellt.

## Umgebungen
TODO - VM Umgebungen & Konfiguraion erläutern 
* Ansible, Vagrant, VirtualBox, pm2, NGINX

## Monitoring
TODO - Prometheus & Grafana

## Gründe für die Technologiewahl

* GitHub:
* Jenkins: 
* TODO
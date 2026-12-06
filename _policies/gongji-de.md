---
layout: policy
title: "Gongji · Datenschutz"
document_title: "Datenschutz"
app: gongji
app_name: Gongji
lang: de
permalink: /de/app/gongji/privacy/
translation_group: gongji-privacy
sections: gongji_policy_sections
updated: "2026-12-06"
policy_version: "1.2"
description: "Fotos und Berichte liegen auf dem iPhone. Nutzungsanalyse und Absturzdiagnose sind optional."
---

## Daten auf dem Gerät {#local}

Gongji für iPhone (`com.macrzhou.gongji`) vom Vanto-Team erfordert kein Konto. Fotos, Wasserzeichen, Aufnahmeorte, Projekte, Notizen und PDFs werden auf dem Gerät verarbeitet und gespeichert. Es gibt keine Werbung und keinen automatischen Cloud-Abgleich. Der Datenordner ist von automatischen Gerätebackups ausgenommen.

## Berechtigungen {#permissions}

Du kannst ohne Berechtigungen beginnen. Die Kamera wird zum Fotografieren benötigt, der Standort für Wasserzeichen und die Umgebungssuche. Ist die Ortsangabe im Wasserzeichen aktiv, ermittelt Gongji bei geöffnetem Sucher den Standort. Bei der Adress- und Umgebungssuche können Standort und Suchbegriffe an Apple gehen.

Gongji importiert nur ausgewählte Bilder und fragt beim Speichern nach der Erlaubnis, Bilder zu „Fotos“ hinzuzufügen. Das Mikrofon wird nur beim Diktieren genutzt. Die Spracherkennung läuft auf dem Gerät, Aufnahmen werden nicht gespeichert. Berechtigungen kannst du in den iPhone-Einstellungen ändern.

## Analyse und Abos {#services}

Nutzungsanalyse und Absturzdiagnose sind standardmäßig aus. Du kannst sie unter Einstellungen → Datenschutz jederzeit ein- und ausschalten. Wenn sie aktiv sind, können Firebase Analytics und Crashlytics Nutzungs-, Diagnose- und Abokaufereignisse verarbeiten. Beim Ausschalten endet die weitere Erfassung. Fragen zur Aufbewahrung und Löschanfragen kannst du an die unten genannte Adresse senden. Google kann die App-Instanz-ID, Geräte- und Systemdaten, Nutzungsereignisse, Absturzberichte und die aus der IP-Adresse geschätzte Region verarbeiten. Gongji verwendet keine Klarnamen- oder Werbe-ID und sendet weder Fotos noch Aufnahmekoordinaten, Projektdaten oder Texte an Firebase.

Apple StoreKit wickelt Käufe, Verlängerungen und Wiederherstellungen ab. Gongji prüft Transaktionen und Ansprüche und zählt Gratisexporte im Schlüsselbund des Geräts.

[Datenschutz bei Firebase](https://firebase.google.com/support/privacy) · [Datenschutz bei Apple](https://www.apple.com/legal/privacy/)

## Teilen und Löschen {#control}

Beim Bildexport werden die ursprünglichen EXIF- und GPS-Daten entfernt. Sichtbare Ortsangaben und Markierungen bleiben. Berichte und Backups können Projektdaten enthalten. Prüfe vor dem Teilen Inhalt und Empfänger. Gelöschte Fotos und Projekte lassen sich bis zu 30 Tage lang wiederherstellen. Geteilte Dateien, Backups und Kopien in „Fotos“ musst du separat löschen.

## Kontakt {#contact}

Sende Datenschutzanfragen per E-Mail. Füge keine Fotos, Projektdaten oder Backups bei.

[{{ site.contact_email }}](mailto:{{ site.contact_email }}?subject=Gongji%20privacy) · [Hilfe](/de/app/gongji/)

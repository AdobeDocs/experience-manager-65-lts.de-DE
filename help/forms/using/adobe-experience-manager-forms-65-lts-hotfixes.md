---
title: Hotfixes für Adobe Experience Manager Forms 6.5 LTS
description: Enthält Informationen zum Herunterladen und Installieren eines Hotfixes für AEM Forms 6.5 LTS. Informationen zu AEM 6.5 (nicht-LTS) finden Sie im Artikel AEM 6.5 Forms Hotfixes .
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: e485100f-3e16-4fd4-a8ce-af771d765dd1
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 3c24f3a201b510aadb216accab6307a3fcefeb2b
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 10%
---
# Hotfixes für Adobe Experience Manager Forms 6.5 LTS{#aem-form-hotfix}

In diesem Artikel werden die wichtigen Korrekturen aufgeführt, die implementiert wurden, um bekannte Probleme zu beheben, die Systemstabilität zu verbessern und die Gesamtleistung von AEM Forms 6.5 LTS zu verbessern.


Dieser Artikel gilt für AEM Forms 6.5 LTS. Für AEM 6.5-Bereitstellungen (keine LTS) finden Sie weitere Informationen unter [Adobe Experience Manager Forms Hotfixes](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/release-notes/aem-forms-hotfix).

>[!NOTE]
>
> Die folgenden Hinweise zu kumulativen Hotfixes gelten für den AEM Forms 6.5 LTS Service Pack 2 JEE-Hotfix.
>
> Die Hotfixes sind kumulativ konzipiert und umfassen alle vorherigen Fehlerbehebungen. Wenn Sie das neueste Hotfix auf eine Version anwenden, wird nicht nur das jüngste Problem behoben, sondern das Hotfix enthält auch alle vorherigen Fehlerbehebungen und Verbesserungen.

## Hotfixes für AEM Forms 6.5 LTS {#hotfix-for-aem-forms}

<table>
  <tbody>
  <tr>
    <td><strong>Datum</strong></td>
    <td><strong>Hotfix-Downloadlink (AEM Software Distribution-Link)</strong></td>
    <td><strong>Behobene Probleme</strong></td>
  </tr>
  <tr>
    <td>
      <strong>26. November 2026</strong><br>
      <em>Gilt für:</em> AEM Forms 6.5 LTS Service Pack 3 JEE-Bereitstellungen<br>
    </td>
    <td>
      <ul>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/WebSphere/Linux/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-LINUX-WEBSPHERE.TAR.GZ">Hotfix für AEM Forms 6.5 LTS SP3 unter Linux für WebSphere JEE-Server</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/WebSphere/Win/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-WIN-WEBSPHERE.ZIP">Hotfix für AEM Forms 6.5 LTS SP3 unter Windows für WebSphere JEE-Server</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/JBoss/Linux/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-LINUX-JBOSS.TAR.GZ">Hotfix für AEM Forms 6.5 LTS SP3 unter Linux für JBoss JEE-Server</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/JBoss/Win/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-WIN-JBOSS.ZIP">Hotfix für AEM Forms 6.5 LTS SP3 unter Windows für JBoss JEE-Server</a></li>
      </ul>
      <p>Voraussetzungen und Installationsanweisungen für den SP3 JEE-Hotfix werden nach Bestätigung durch die Technikerin bzw. den Techniker hinzugefügt.</p>
    </td>
    <td>
      <ul>
        <li><strong>FORMS-30060:</strong> Dieser Hotfix behebt PDF Generator-Fehler beim Konvertieren von PostScript- (.ps), EPS- und PRN-Dateien in PDF, die durch einen Absturz im nativen Konvertierungsprozess verursacht wurden.</li>
        <li><strong>FORMS-25674:</strong> Dieses Hotfix behebt ein Problem, bei dem beim Öffnen von Interaktive Kommunikation in der Benutzeroberfläche für Agenten anstelle des Briefinhalts eine leere Seite angezeigt wird.</li>
        <li><strong>FORMS-25563:</strong> Dieser Hotfix behebt Probleme, bei denen Entwurfsbriefe für interaktive Kommunikationen beim Laden hängen bleiben oder nach dem Speichern oder Öffnen der Druckvorschau fehlende Leerzeichen und unerwünschte „x“-Zeichen anzeigen.</li>
      </ul>
      <p>Dieser Hotfix behebt mehrere Sicherheitslücken. Einzelheiten zu den Fehlerbehebungen finden Sie im Adobe-Sicherheitsbulletin .</p>
      <p>Sofern verfügbar, wird ein Link zum entsprechenden Adobe-Sicherheitsbulletin hinzugefügt.</p>
    </td>
  </tr>
  <tr>
    <td>
      <strong>21. September 2026</strong><br>
      <em>Gilt für:</em> AEM Forms 6.5 LTS Service Pack 2 JEE-Bereitstellungen (JBoss, WebLogic, WebSphere)<br>
    </td>
    <td>
    <p><strong>Um diesen Hotfix zu installieren, führen Sie die folgenden Schritte in der richtigen Reihenfolge aus:</strong></p>
    <p><strong>Schritt 1: Patch installieren</strong></p>
    <ul>
    <strong>JBoss:</strong>
    <li>Windows- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/jboss/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-jboss.zip">Hotfix für AEM Forms 6.5 LTS SP2 unter Windows für JBoss JEE-Server</a></li>
    <li>Linux- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/jboss/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-jboss.tar.gz">Hotfix für AEM Forms 6.5 LTS SP2 unter Linux für JBoss JEE-Server</a></li>
    <strong>WebLogic:</strong>
    <li>Windows- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/weblogic/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-weblogic.zip">Hotfix für AEM Forms 6.5 LTS SP2 unter Windows für Weblogic JEE-Server</a></li>
    <li>Linux- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/weblogic/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-weblogic.tar.gz">Hotfix für AEM Forms 6.5 LTS SP2 unter Linux für Weblogic JEE-Server</a></li>
    <strong>WebSphere:</strong>
    <li>Windows- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/websphere/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-websphere.zip">Hotfix für AEM Forms 6.5 LTS SP2 unter Windows für Websphere JEE Server</a></li>
    <li>Linux- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/websphere/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-websphere.tar.gz">Hotfix für AEM Forms 6.5 LTS SP2 unter Linux für Websphere JEE Server</a></li>
    </ul>
    <p>Installieren Sie den Patch mit dem standardmäßigen Patch-Installationsverfahren für AEM Forms on JEE. <!-- TODO: link to the 6.5 LTS JEE patch installation instructions once available --></p>
    <p><strong>Schritt 2: Installieren des Pakets mit der Schwachstellenbehebung</strong></p>
    <ul>
    <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/SP2LTSBundles_VULN-36670.zip">Fehlerbehebungspaket für AEM Forms 6.5 LTS SP2</a></li>
    </ul>
    <ol>
    <li>Öffnen Sie die OSGi-Konsole unter <code>http://&lt;host&gt;:&lt;port&gt;/lc/system/console/bundles</code>.</li>
    <li>Klicken Sie auf <strong>Installieren/Aktualisieren</strong>.</li>
    <li>Select: Die Kontrollkästchen <strong>Bundle starten</strong> und <strong>Pakete aktualisieren</strong>.</li>
    <li>Klicken Sie auf <strong>Datei auswählen</strong> und laden Sie dann das heruntergeladene Bundle hoch.</li>
    <li>Warten Sie, bis sich das Protokoll gelegt hat und das Bundle als <strong>Aktiv</strong> angezeigt wird.</li>
    </ol>
    <p><strong>Schritt 3: Aktualisieren des AEM Forms Workbench-Installationsprogramms</strong></p>
    <p>Sie müssen auf das neueste AEM Forms Workbench-Installationsprogramm aktualisieren. Herunterladen vom <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/fd/workbench/6-5-0-20260902-1-45/Workbench_DVD.zip">AEM Forms Workbench-Installationsprogramm</a>.</p>
    <p><strong>Schritt 4: Client-Bibliotheksdateien aktualisieren (Entwickler)</strong></p>
    <p>Dieser Patch enthält ein umfangreiches Update der SDK-Client-Bibliothek <code>adobe-livecycle-client.jar</code> (siehe <a href="/help/forms/developing/invoking-aem-forms-using-java.md#including-aem-forms-java-library-files">Einschließen von AEM Forms Java-Bibliotheksdateien</a>). Wenn Ihr Projekt diese JAR-Datei verwendet, aktualisieren Sie <code>adobe-livecycle-client.jar</code> im Klassenpfad Ihres Projekts, nachdem Sie den Hotfix installiert haben. Die neueste Version ist unter <code>&lt;AEM_Forms_Installation_dir&gt;\sdk\client-libs\common\adobe-livecycle-client.jar</code> verfügbar.</p>
    <p>Der Hotfix ist kumulativ und kann daher auf AEM Forms 6.5 LTS Service Pack 2 oder ein früheres Service Pack angewendet werden, ohne dass zunächst Service Pack 2 installiert werden muss.</p>
    </td>
    <td>
    <ul>
    <li><b>FORMS-26818</b> Nach der Aktualisierung von Apache Shiro auf Version 2.1.0 kann AEM Forms on JEE für Shiro Security Manager kein Bootstrapping mit <code>NoClassDefFoundError</code> durchführen. Dieser Hotfix stellt erfolgreiches Bootstrapping wieder her.</li>
    <li><b>FORMS-26819</b> AEM Forms on JEE schlägt mit dem Fehler „Keine Klasse gefunden“ für <code>org.owasp.esapi.reference.JavaLogFactory</code> fehl. Dieses Hotfix löst die fehlende Klasse auf.</li>
    <li><b>FORMS-26584, FORMS-26589</b> Nach der Aktualisierung auf AEM Forms 6.5 LTS werden TaskManager-Endpunkte entfernt. Dieses Hotfix stellt die TaskManager-Endpunkte wieder her.</li>
    <li><b>FORMS-26569</b> Bei JEE schlägt der Schritt „Configuration Manager MergeEars“ mit einem DOCTYPE-Deklarationsfehler (<code>ALC-LCM-010-200</code>) aufgrund des sicheren XML-Builders fehl. Mit diesem Hotfix kann der MergeEars-Schritt abgeschlossen werden.</li>
    <li><b>FORMS-25063</b> Protokolle auf Anwendungsebene fehlen in IBM WebSphere Liberty-Bereitstellungen. Dieser Hotfix stellt die Protokollierung auf Anwendungsebene wieder her.</li>
    <li><b>FORMS-24892</b> Bei JBoss schlägt die E-Mail mit „IMAPProvider ist kein Untertyp“ fehl. Dieser Hotfix stellt die E-Mail-Funktionalität auf JBoss wieder her.</li>
    <li><b>FORMS-24692</b> Im WebSphere Liberty Profile (WLP) schlägt die E-Mail mit „Socket konnte nicht in TLS konvertiert werden“ fehl. Dieser Hotfix stellt E-Mail über TLS auf WLP wieder her.</li>
    <li><b>FORMS-26688</b> Aktualisiert die Gibson-Bibliothek auf Version 6.0.29665850.</li>
    <li><b>FORMS-25222</b> Backports für Verbesserungen bei der SAML-Assertionsüberprüfung.</li>
    <li><b>FORMS-26733, FORMS-26734</b> hat Apache Log4j auf Version 2.25.5 aktualisiert.</li>
    <li>Dieses Hotfix enthält auch Sicherheitskorrekturen.</li>
    </ul>
    <p><strong>Build:</strong> AEMForms-6.6.0-0008</p>
    </td>
  </tr>
  <tr>
    <td>
      <strong>9. September 2025</strong><br>
    <td>
    <ul>
    <li>Windows- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[…]1-hotfix-on-add-on/adobe-aemfd-win-pkg-6.1.176-RHF-002.zip">Hotfix2 für AEM Service Pack 6.5 LTS unter Windows</a></li>
    <li>Linux- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[…]Hotfix-on-add-on/adobe-aemfd-linux-pkg-6.1.176-RHF-002.zip">Hotfix2 für AEM Service Pack 6.5 LTS unter Linux</a></li>
     <li>MacOS- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[…]1-Hotfix-on-add-on/adobe-aemfd-osx-pkg-6.1.176-RHF-002.zip">Hotfix2 für AEM Service Pack 6.5 LTS auf MacOS</a></li>
    <td>
    <ul>
    <li>Die Zuverlässigkeit der Formularübermittlung wurde verbessert, indem ein Problem behoben wurde, bei dem Übermittlungen fehlschlagen können, wenn die Server-seitige Validierung (SSV) aktiviert war. Wenn Probleme auftreten, wenden Sie sich an den [Adobe Experience Manager Forms-Support](https://business.adobe.com/in/support/main.html).
    </li>
    </ul>
    </td>    
  </tr>
    </ul>
    </td>    
  </tr>
  <tbody>
</table>

## Herunterladen und Installieren eines OSGi-Hotfixes {#download-install-hotfix}

Dieses Verfahren gilt für OSGi-Hotfixes. Es handelt sich nicht um ein Installationsverfahren für den oben aufgeführten SP3 JEE-Hotfix.

Führen Sie die folgenden Schritte aus, um das Hotfix herunterzuladen und zu installieren:

1. Laden Sie das [Hotfix](#hotfix-for-aem-forms) über den Software Distribution-Link herunter.
1. Extrahieren Sie die Hotfix-Archivdatei, damit Sie ein Experience Manager-Paket (.zip) und Bundle-Dateien (.jar) abrufen können.
1. Laden Sie das Paket (.zip) über den [Paket-Manager](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/administering/contentmanagement/package-manager.html?lang=de#accessing) hoch und installieren Sie es.
1. Öffnen Sie die Pakete des Konfigurations-Managers `https://server:host/system/console/bundles`, laden Sie sie hoch und installieren Sie das Paket (.jar). Das Hotfix wird installiert.

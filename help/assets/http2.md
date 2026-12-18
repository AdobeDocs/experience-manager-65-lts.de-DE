---
title: Bereitstellung von Inhalten per HTTP/2
description: Erfahren Sie, wie HTTP/2 die Kommunikation zwischen Browsern und Servern verbessert, eine schnellere Übertragung von Informationen ermöglicht und die benötigte Verarbeitungsleistung verringert.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
role: User, Admin
feature: Publishing,Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 7576e0e3-b05a-483b-9d38-316ddf0d5816
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: f59890ff-de81-47d5-9ef8-7ab2dd10c6c3
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: f901afa4-5613-4581-add5-219fa5f03fb5
    internal-label: Publishing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 53%
---
# Bereitstellung von Inhalten per HTTP/2 {#http-delivery-of-content}

Adobe freut sich, die Bereitstellung von Inhalt über HTTP/2 zu präsentieren, die eine Verbesserung der Leistung mit sich bringt.

>[!NOTE]
>
>Für diese Funktion müssen Sie das im Lieferumfang von Adobe Experience Manager Dynamic Media enthaltene Standard-CDN verwenden. Andere benutzerdefinierte CDN werden von dieser Funktion nicht unterstützt.

## Was ist HTTP/2? {#what-is-http}

HTTP/2 verbessert die Kommunikation zwischen Browsern und Servern. Sie ermöglicht eine schnellere Übertragung von Informationen und verringert gleichzeitig den Verarbeitungsaufwand.

Auf der folgenden Website werden HTTP/2 und seine Vorteile kurz und einfach beschrieben:

[Was Sie über HTTP/2 wissen müssen](https://www.engadget.com/2015-02-24-what-you-need-to-know-about-http-2.html)

## Was sind die wichtigsten Vorteile der Umstellung auf die Bereitstellung von Inhalt über HTTP/2? {#what-are-the-key-benefits-of-moving-to-http-for-content-delivery}

Die Leistungsverbesserung kann stark variieren. Sie basiert auf Faktoren wie dem Code Ihrer Website, der Nutzung von Dynamic Media sowie dem Gerät, dem Bildschirm und dem Standort des Verbrauchers.

Von Adobe durchgeführte Prüfungen führten zu folgenden Ergebnissen:

* Bei Bildern wurde die Reaktionszeit je nach Gerät und Browser um 7-28 % verbessert. Die bedeutendste Leistungssteigerung war bei iOS-Geräten zu beobachten.
* Die Ladezeitleistung für Viewer wurde um bis zu 15 % verbessert.

Siehe auch [Einführung in HTTP/2](https://techdocs.akamai.com/tutorials/docs/introducing-http-2)

## Bin ich berechtigt, auf HTTP/2 umzustellen? {#am-i-eligible-to-switch-over-to-http}

Um HTTP/2 verwenden zu können, müssen Sie die folgenden Voraussetzungen erfüllen:

* Sie verwenden sicheres HTTPS für Ihre Rich Media-Anforderungen.
* Verwenden Sie das von Adobe gebündelte CDN (Content Delivery Network) als Teil Ihrer Dynamic Media-Lizenz.
* Verwenden Sie eine dedizierte Domain (non-company-h.assetsadobe#.com).

  Wenn Sie bereits über eine dedizierte Domain verfügen, können Sie diese Funktion über den Kunden-Support von Adobe aktivieren lassen.

  Wenn Sie nicht über eine dedizierte Domain verfügen, wird Adobe Ihre Umstellung auf HTTP/2 für 2018 einplanen.

## Wie verläuft der Prozess für die Aktivierung von HTTP/2 für mein Dynamic Media-Konto? {#what-is-the-process-for-enabling-http-for-my-dynamic-media-account}

Sie initiieren die Anfrage zur Aktivierung von HTTP/2; sie wird nicht automatisch ausgeführt.

1. Um HTTP/2 zu aktivieren, stellen Sie eine Anfrage an den Kunden-Support von Adobe. Siehe [Öffnen eines Support-Tickets](https://experienceleague.adobe.com/de?support-solution=General&lang=de&support-tab=home#support).

   1. In der Anfrage geben Sie folgende Informationen an:

      1. Name des Hauptansprechpartners, E-Mail, Telefon.
      1. Alle Domains, die auf HTTP/2 umgestellt werden sollen.
      1. Vergewissern Sie sich, dass Sie sicheres HTTPS für Rich-Media-Anforderungen verwenden.
      1. Vergewissern Sie sich, dass Sie das CDN über Adobe verwenden und keine direkte Beziehung zum CDN-Anbieter haben.
      1. Stellen Sie sicher, dass Sie eine dedizierte Domain verwenden. Wenn Sie Dynamic Media verwenden, müssen Sie eine dedizierte Domain verwenden.

   1. Der Kunden-Support nimmt Sie in der Reihenfolge der eingegangenen Anfragen in die HTTP/2-Kundenwarteschlange auf.
   1. Wenn Adobe für die Bearbeitung Ihrer Anfrage bereit ist, setzt sich der Support mit Ihnen in Verbindung, um die Umstellung zu koordinieren und ein Zieldatum festzulegen.
   1. Sie werden nach Abschluss benachrichtigt und können überprüfen, ob die Umstellung auf HTTP/2 erfolgreich war.

      Da der Browser diese Informationen nicht bereitstellt, müssen Sie eine Erweiterung herunterladen.

      Für Firefox und Chrome gibt es eine Erweiterung namens „HTTP/2 and SPDY Indicator“. Da Browser HTTP/2 nur bei sicheren Verbindungen unterstützen, muss zur Verifizierung eine URL mit https aufgerufen werden. Wenn HTTP/2 unterstützt wird, zeigt die Erweiterung dies mit einem blauen Flash-Symbol und der Kopfzeile „X-Firefox-Spdy“: „h2“ an.

## Wann kann ich mit der Umstellung auf HTTP/2 rechnen? {#when-can-i-expect-to-be-transitioned-over-to-http}

Anfragen werden in der Reihenfolge verarbeitet, in der sie beim Support eingehen.

>[!NOTE]
>
>Es kann zu einer erheblichen Verzögerung kommen, da die Umstellung auf HTTP/2 die Löschung des Caches erfordert. Es können daher nur wenige Umstellungen zugleich durchgeführt werden.

## Welche Risiken sind mit der Umstellung auf HTTP/2 verbunden? {#what-are-the-risks-with-moving-to-http}

Die Umstellung auf HTTP/2 löscht Ihren Cache im CDN, da eine neue CDN-Konfiguration erforderlich ist.

Der nicht zwischengespeicherte Inhalt wird direkt an die ursprünglichen Server von Adobe übertragen, bis der Cache neu aufgebaut wird. Aus diesem Grund führt Adobe nur wenige Umstellungen gleichzeitig durch, wodurch eine akzeptable Leistung aufrechterhalten werden kann, wenn Anforderungen aus der Quelle abgerufen werden.

## Wie kann festgestellt werden, ob eine URL oder eine Website mit HTTP/2 aktiviert wurde? {#how-can-you-verify-whether-a-url-or-website-is-activated-with-http}

Da der Browser nicht auf diese Tatsache hinweist, muss eine Erweiterung heruntergeladen werden.

Für Firefox und Chrome gibt es eine Erweiterung namens „HTTP/2 and SPDY Indicator“. Da Browser HTTP/2 nur bei sicheren Verbindungen unterstützen, muss für die Verifizierung eine URL mit https aufgerufen werden. Wenn HTTP/2 unterstützt wird, wird dies durch die Erweiterung mit einem blauen Flash-Symbol und der Kopfzeile `X-Firefox-Spdy`: `h2` angezeigt.

---
title: Konfigurieren eines Firmen-Alias-Kontos für Dynamic Media
description: Erfahren Sie, wie Sie ein Firmen-Alias-Konto in Dynamic Media konfigurieren.
contentOwner: Rick Brough
topic-tags: administering
content-type: reference
feature: Image Profiles
role: User,Admin
mini-toc-levels: 4
solution: Experience Manager, Experience Manager Assets
exl-id: a058b4ba-8351-4c5f-87be-566620fb8876
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: d4b6216b-4a89-4ff0-8ac0-5a699ba23100
    internal-label: Images and videos
subfeature_v2:
  - id: afe09f80-87de-4606-96de-7aecd50f1a65
    internal-label: Image profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: c6991d84a512b29a4c13d0e29120b6d2d2d757e9
workflow-type: tm+mt
source-wordcount: '660'
ht-degree: 59%
---
<!--
hide: true
-->

# Informationen zum Konfigurieren eines Firmen-Alias-Kontos in Dynamic Media {#about-dm-alias-acct}

Dynamic Media-URLs und der Viewer-Einbettungs-Code enthalten den Namen Ihres Firmenkontos. Dieser Kontoname wurde zum Zeitpunkt der Bereitstellung von Dynamic Media erstellt. Ihr Unternehmen wurde akquiriert oder umbenannt, oder Sie möchten einen einprägsameren Namen verwenden. In solchen Fällen ist es schwierig, den Namen Ihres Unternehmenskontos in allen URLs und im Viewer-Einbettungs-Code, den das System standardmäßig bereitstellt, manuell zu aktualisieren. Darüber hinaus besteht die Möglichkeit, dass sich dies auf Ihr vorhandenes Dynamic Media-Repository auswirken oder Live-Inhalte beeinflussen kann. Um dieses Problem zu beheben, können Sie ein Firmen-Alias-Konto in Dynamic Media konfigurieren.

Ein Firmen-Alias-Konto in Dynamic Media stellt sicher, dass alle standardmäßigen Dynamic Media-URLs und der Viewer-Einbettungs-Code in der Benutzeroberfläche alle Aktualisierungen an Ihrem Geschäftskontext widerspiegeln, z. B. ein Rebranding. Ein Alias-Konto verbessert auch Ihre SEO (Suchmaschinenoptimierung), da die Dynamic Media-URLs und der Viewer-Einbettungs-Code den neuen Namen des Unternehmenskontos widerspiegeln.

Beachten Sie beim Konfigurieren eines Firmen-Alias-Kontos in Dynamic Media Folgendes:

* Vorhandene Dynamic Media-URLs oder Viewer-Einbettungs-Code in Ihren digitalen *live*-Eigenschaften müssen manuell aktualisiert werden, um den neuen Alias-Namen wiederzugeben. Alle URLs oder Viewer-Einbettungs-Code mit Ihrem ursprünglichen Dynamic Media-Firmennamen funktionieren jedoch weiterhin für vorhandene oder neue Assets.
* Die Funktion des Firmen-Alias-Kontos in Dynamic Media ist auf den Authoring-Modus und den Versand in Experience Manager Assets beschränkt. Der Aliasname einer Firma funktioniert nicht mit Experience Manager Sites. WCM-Komponenten (Web Content Management) werden für diese Änderung nicht aktualisiert. Diese Komponenten funktionieren weiterhin mit dem ursprünglichen Dynamic Media-Unternehmensnamen zum Abrufen von Dynamic Media Assets.
* Sie können auf der Seite **[!UICONTROL Dynamic Media-Konfiguration bearbeiten]** nur ein Firmen-Alias-Konto einrichten. Sie können jedoch über einen Support-Fall beliebig viele Firmen-Alias-Konten erstellen und den erforderlichen Aliasnamen manuell in den Dynamic Media-URLs oder im Viewer-Einbettungs-Code widerspiegeln.
* Die standardmäßige Funktion [Cache-Invalidierung](/help/assets/invalidate-cdn-cache-dynamic-media.md) von Dynamic Media macht die URLs mit Firmen- und Firmen-Alias-Konten ungültig, die auf der Seite „Dynamic Media-Konfiguration“ in Cloud Services konfiguriert sind.
* Wenn Sie ein Firmen-Alias-Konto auf der Seite **[!UICONTROL Dynamic Media-Konfiguration bearbeiten]** konfigurieren, müssen Sie die URLs für *sowohl* das **[!UICONTROL Firmenkonto]** als auch das **[!UICONTROL Firmen-Alias-Konto]** gleichzeitig ungültig machen, damit die Cache-Invalidierung erfolgreich ist.

Weitere Informationen finden Sie unter [Erstellen einer Dynamic Media-Konfiguration in Cloud Services](/help/assets/config-dms7.md#configuring-dynamic-media-cloud-services)

## Konfigurieren eines Firmen-Alias-Kontos für Dynamic Media {#configure-dm-alias-account}

Sie beginnen mit der Konfiguration eines Firmen-Alias-Kontos in Dynamic Media, indem Sie zunächst einen Support-Fall einreichen. Dieser Schritt ist erforderlich.

1. [Verwenden Sie die Admin Console, um einen Support-Fall zu erstellen](https://helpx.adobe.com/de/enterprise/using/support-for-experience-cloud.html).
1. Geben Sie in Ihrem Support-Fall die folgenden Informationen an:

   * Der Firmen-Aliasname in Dynamic Media, den Sie verwenden möchten. Der Name darf *nur* Buchstaben (gemischte Groß- und Kleinschreibung erlaubt), Zahlen, Bindestriche und Unterstriche enthalten.
   * Ihre Region.
   * Ob zuvor [Regelsätze](/help/assets/using-rulesets-to-transform-urls.md) verwendet wurden, um die Bereitstellung von Dynamic Media-Inhalten über einen alternativen Dynamic Media-Firmenkontonamen zu erreichen.

1. Nachdem der Support das Alias-Konto für Dynamic Media erstellt hat, wählen Sie in der Experience Manager as a Cloud Service-Autoreninstanz das Experience Manager as a Cloud Service-Logo aus, um auf die globale Navigationskonsole zuzugreifen.
1. Wählen Sie auf der linken Seite der Konsole das Symbol „Tools“ und anschließend **[!UICONTROL Cloud Services > Dynamic Media-Konfiguration]** aus.
1. Wählen Sie auf der Seite zur Dynamic Media-Konfiguration im linken Bereich **[!UICONTROL global]** aus (wählen Sie nicht das Ordnersymbol links neben **[!UICONTROL global]** aus). Wählen Sie dann **[!UICONTROL Bearbeiten]** aus.

   ![Textfeld „Firmen-Alias in Dynamic Media“](/help/assets/assets-dm/dm-company-alias.png)

1. Geben Sie auf der Seite **[!UICONTROL Dynamic Media-Konfiguration bearbeiten]** im Textfeld **[!UICONTROL Firmen-Alias]** den Namen des Alias-Kontos für Dynamic Media ein, den Sie zuvor in Ihrem Support-Fall angegeben haben.
1. Klicken Sie oben rechts auf der Seite auf **[!UICONTROL Speichern]**.
Das Firmen-Alias-Konto in Dynamic Media ist jetzt gespeichert und aktiviert. Alle URLs und der Viewer-Einbettungs-Code für vorhandene und neue Assets spiegeln jetzt den neuen Aliasnamen des Unternehmens wider.

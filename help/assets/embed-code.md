---
title: Einbetten des Dynamic Media-Video-, Bild- oder Dimensional-Viewers auf einer Web-Seite
description: Erfahren Sie, wie Sie Dynamic Media-Videos, -Bilder oder -3D-Bilder in eine Web-Seite einbetten.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Viewers
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: b98729d3-111a-446b-915a-ca85b3cd75f0
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: bd0d2470-932c-4269-8eca-6d939b72d9ef
    internal-label: Dynamic Media
subfeature_v2:
  - id: d17d085a-e808-49dd-b9a6-85a996b999bd
    internal-label: Viewers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '387'
ht-degree: 70%
---
# Einbetten des Dynamic Media-Video-, Adobe Image Viewer- oder Dimensional-Viewers auf einer Web-Seite {#embedding-the-video-or-image-viewer-on-a-web-page}

Verwenden Sie die **[!UICONTROL Einbettungs-Code]**-Funktion, wenn Sie das Video wiedergeben oder ein Asset anzeigen möchten, das auf einer Web-Seite eingebettet ist. Kopieren Sie den Einbettungs-Code in die Zwischenablage, damit Sie ihn in Ihre Web-Seiten einfügen können. Das Bearbeiten des Codes ist im Dialogfeld **[!UICONTROL Einbettungs-Code]** nicht zulässig.

Betten Sie URLs nur dann ein, wenn Sie Adobe Experience Manager *nicht* als Ihr WCM verwenden. Wenn Sie Experience Manager als Ihr WCM verwenden, [fügen Sie die Assets direkt zu Ihrer Seite hinzu](adding-dynamic-media-assets-to-pages.md).

Siehe [Verknüpfen von URLs mit einer Web-Anwendung](linking-urls-to-yourwebapplication.md).

Siehe [Bereitstellen optimierter Bilder für eine responsive Website](responsive-site.md).

>[!NOTE]
>
>Der Einbettungs-Code kann erst kopiert werden, nachdem Sie das ausgewählte Asset veröffentlicht haben. Darüber hinaus müssen Sie die Viewer-Vorgabe oder die Bildvorgabe veröffentlichen.
>
>Siehe [Veröffentlichen von Assets](publishing-dynamicmedia-assets.md).
>
>Siehe [Veröffentlichen von Viewer-Vorgaben](managing-viewer-presets.md#publishing-viewer-presets).
>
>Siehe [Veröffentlichen von Bildvorgaben](managing-image-presets.md#publishing-image-presets).

**So betten Sie den Dynamic Media-Video-, Adobe Image Viewer- oder Dimensional-Viewer auf einer Web-Seite ein:**

1. Navigieren Sie zum *veröffentlichten* Video- oder Bild-Asset, dessen Einbettungs-Code Sie kopieren möchten.

   Denken Sie daran, dass der Einbettungs-Code nur *nach* der ersten *Veröffentlichung* der Assets kopiert werden können. Darüber hinaus müssen die Viewer-Vorgabe oder die Bildvorgabe ebenfalls veröffentlicht werden.

   Siehe [Veröffentlichen von Assets](publishing-dynamicmedia-assets.md).

   Siehe [Veröffentlichen von Viewer-Vorgaben](managing-viewer-presets.md#publishing-viewer-presets).

   Siehe [Veröffentlichen von Bildvorgaben](managing-image-presets.md#publishing-image-presets).

1. Wählen Sie in der linken Navigation im Dropdown-Menü **[!UICONTROL Viewer]** aus.
1. Wählen Sie im linken Navigationsbereich einen Namen für die Viewer-Vorgabe aus. Die Viewer-Vorgabe wird auf das Asset angewendet.
1. Klicken Sie auf **[!UICONTROL Einbetten]**.
1. Kopieren Sie im Dialogfeld **[!UICONTROL Einbettungs-Code]** den gesamten Code in die Zwischenablage und klicken Sie dann auf **[!UICONTROL Schließen]**.
1. Fügen Sie den Einbettungs-Code in die Web-Seiten ein.

## Bereitstellen der Dynamic Media-Assets mit HTTP/2 {#using-http-to-deliver-your-dynamic-media-assets}

HTTP/2 ist das neue, aktualisierte Web-Protokoll, das die Kommunikation zwischen Browser und Servern verbessert. Es beschleunigt die Übertragung von Informationen und reduziert die erforderliche Prozessorleistung. Die Bereitstellung von Dynamic Media Assets kann jetzt über HTTP/2 erfolgen, was bessere Antwort- und Ladezeiten bietet.

Unter [Bereitstellung von Inhalten über HTTP/2](http2.md) finden Sie ausführliche Informationen zu den ersten Schritten mit HTTP/2 mit Ihrem Dynamic Media-Konto.

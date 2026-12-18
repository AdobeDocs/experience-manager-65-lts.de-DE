---
title: Aktivieren des Hotlink-Schutzes in Dynamic Media
description: Informationen zum Aktivieren des Hotlink-Schutzes in Dynamic Media.
contentOwner: Rick Brough
topic-tags: dynamic-media
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
content-type: reference
role: User, Admin
feature: Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 56eb956e-c6a8-464b-980a-28e0dab0da7c
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 46%
---
# Konfigurieren des Hotlink-Schutzes in Dynamic Media {#activating-hotlink-protection-in-dynamic-media}

Beim Hotlinking wird der HTML-Code von einer Drittanbieter-Website verwendet, um ein Bild von Ihrer Website anzuzeigen. Die Bandbreite wird bei jeder Bildanforderung beansprucht, da der Browser des Besuchers direkt von Ihrem Server darauf zugreift. Der Hotlink-*Schutz* ist eine Methode, um zu verhindern, dass andere Websites direkte Links auf Bilder, CSS oder JavaScript auf Ihren Webseiten erstellen. Diese Konfiguration hilft, die unnötige Bandbreitennutzung unter Ihrem Dynamic Media-Konto zu reduzieren.

[Der Experience Manager-Kunden-Support](https://experienceleague.adobe.com/de?support-solution=Experience+Manager&support-tab=home&lang=de#support) kann einen Filter für Verweise auf CDN-Ebene (Content Delivery Network) konfigurieren, sodass Dynamic Media-Inhalte nur für Websites übermittelt werden, die auf der Liste der zulässigen Websites für die Domain stehen.

>[!NOTE]
>
>Für diese Funktion müssen Sie das im Lieferumfang von Adobe Experience Manager Dynamic Media enthaltene Standard-CDN verwenden. Andere benutzerdefinierte CDN werden von dieser Funktion nicht unterstützt. Um den Hotlink-Schutz zu aktivieren, muss ein Administrator ein Adobe-Support-Ticket senden, um die Konfigurationsänderung an Ihrem Dynamic Media-Konto anzufordern. Für die Aktivierung des Hotlink-Schutzes fallen keine zusätzlichen Kosten an.

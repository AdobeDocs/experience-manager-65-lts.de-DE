---
title: Anwenden von Dynamic Media-Bildvorgaben
description: Erfahren Sie, wie Sie durch Assets Bilder mit unterschiedlichen Größen und Formaten oder anderen dynamisch generiertem Bildeigenschaften dynamisch bereitstellen können.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Image Presets
role: User,Admin
solution: Experience Manager, Experience Manager Assets
exl-id: f4d3a5f1-9348-433f-9c9f-84075a7ab912
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: d4b6216b-4a89-4ff0-8ac0-5a699ba23100
    internal-label: Images and videos
subfeature_v2:
  - id: a16e03b7-8456-4383-8860-31ab5ab00e9e
    internal-label: Image presets
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 80%
---
# Anwenden von Dynamic Media-Bildvorgaben {#applying-image-presets}

Bildvorgaben ermöglichen es Assets, Bilder in unterschiedlichen Größen, Formaten oder mit anderen dynamisch generierten Bildeigenschaften dynamisch bereitzustellen. Sie können eine Vorgabe auswählen, wenn Sie Bilder exportieren. Die Vorgabe formatiert Bilder entsprechend den Spezifikationen, die Ihr Administrator festgelegt hat.

Darüber hinaus können Sie eine responsive Bildvorgabe auswählen (nach der Auswahl durch die Schaltfläche **[!UICONTROL RESS]** gekennzeichnet).

In diesem Abschnitt wird beschrieben, wie Sie Bildvorgaben verwenden. [Admins können Bildvorgaben erstellen und konfigurieren](managing-image-presets.md).

>[!NOTE]
>
>Die intelligente Bildbearbeitung funktioniert mit vorhandenen Bildvorgaben und verwendet während der Bereitstellung Intelligenz, um die Größe der Bilddateien je nach Browser oder Geschwindigkeit der Netzwerkverbindung weiter zu reduzieren. Weitere Informationen finden Sie unter [Intelligente Bildbearbeitung](imaging-faq.md).

Sie können jederzeit bei der Vorschau eines Bildes eine Bildvorgabe darauf anwenden.

>[!NOTE]
>
>In Dynamic Media – Scene7-Modus werden Bildvorgaben nur für Bild-Assets unterstützt.

**So wenden Sie Dynamic Media-Bildvorgaben an:**

1. Öffnen Sie das Asset und klicken Sie in der linken Leiste im Dropdown-Menü auf **[!UICONTROL Ausgabedarstellungen]**.

   >[!NOTE]
   >
   >* Statische Ausgabedarstellungen werden in der oberen Hälfte angezeigt. Dynamische Ausgabedarstellungen werden in der unteren Hälfte angezeigt. Bei dynamischen Ausgabedarstellungen (und nur bei diesen) können Sie das Bild mit der URL anzeigen. Die Schaltfläche **[!UICONTROL URL]** wird nur angezeigt, wenn Sie eine dynamische Ausgabedarstellung auswählen. Die Schaltfläche **[!UICONTROL RESS]** wird nur angezeigt, wenn Sie eine responsive Bildvorgabe auswählen.
   >
   >* Das System zeigt mehrere Ausgabedarstellungen, wenn Sie **[!UICONTROL Ausgabedarstellungen]** in der Detailansicht eines Assets auswählen. Sie können die Anzahl der angezeigten Vorgaben erhöhen. Siehe [Erhöhen der Anzahl der angezeigten Bildvorgaben](managing-image-presets.md#increasing-or-decreasing-the-number-of-image-presets-that-display).

   ![chlimage_1-208](assets/chlimage_1-208.png)

1. Führen Sie einen der folgenden Schritte aus:

   * Select bietet eine dynamische Ausgabedarstellung, um die Bildvorgabe in der Vorschau anzuzeigen.
   * Um das Popupfenster anzuzeigen, wählen Sie **[!UICONTROL URL]**, **[!UICONTROL Einbetten]** oder **[!UICONTROL RESS]** aus.

   >[!NOTE]
   >
   >Wenn das Asset *und* die Bildvorgabe noch nicht veröffentlicht wurden, ist die Schaltfläche **[!UICONTROL URL]** (bzw. die Schaltflächen **[!UICONTROL URL]** und **[!UICONTROL RESS]**, falls zutreffend) nicht verfügbar.
   >
   >Beachten Sie auch, dass Bildvorgaben automatisch auf einem -Server für Dynamic Media veröffentlicht werden.

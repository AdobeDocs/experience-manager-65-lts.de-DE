---
title: Best Practices für die Optimierung der Bildqualität in Dynamic Media
description: Erfahren Sie mehr über die Best Practices für die Optimierung der Bildqualität in Dynamic Media.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Asset Management
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 30038003-e307-46d1-b5f9-624d98a672a7
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: 7d2b2ec8-499c-5434-9ffd-9218cd71f683
    internal-label: Asset Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 65d084d16fde8600a9561cd94c84c8a78d9b4258
workflow-type: tm+mt
source-wordcount: '1451'
ht-degree: 61%
---
# Best Practices für die Optimierung der Bildqualität in Dynamic Media {#best-practices-for-optimizing-the-quality-of-your-images}

Die Optimierung der Bildqualität kann zeitaufwendig sein, da viele Faktoren zum Rendern akzeptabler Ergebnisse beitragen. Das Ergebnis ist teilweise subjektiv, da jeder Mensch die Bildqualität unterschiedlich wahrnimmt. Strukturierte Tests sind unerlässlich.

Adobe Experience Manager umfasst mehr als 100 Bildbereitstellungsbefehle für Dynamic Media, mit denen Bilder angepasst und optimiert und Ergebnisse gerendert werden können. Mit den folgenden Richtlinien können Sie den Prozess anhand von einigen wesentlichen Befehlen und Best Practices optimieren und schnell angemessene Ergebnisse erzielen.

## Best Practices für das Bildformat (`&fmt=`) {#best-practices-for-image-format-fmt}

* JPG oder PNG sind die beste Wahl, um Bilder in guter Qualität und mit angemessener Größe und angemessenem Gewicht bereitzustellen.
* Wenn kein Formatsbefehl in der URL angegeben ist, wird standardmäßig JPG bei der Bildbereitstellung von Dynamic Media verwendet.
* JPG komprimiert im Verhältnis 10:1 und erzeugt in der Regel kleinere Bilddateigrößen. PNG-Dateien werden mit einem Verhältnis von etwa 2:1 komprimiert, außer manchmal, wenn Bilder einen weißen Hintergrund haben. Normalerweise sind PNG-Dateigrößen größer als die einer JPEG.
* JPG nutzt die verlustreiche Komprimierung. Das heißt, dass Bildelemente (Pixel) bei der Komprimierung verloren gehen. PNG verwendet dagegen die verlustfreie Komprimierung.
* JPG komprimiert Fotos oft mit besserer Wiedergabetreue als synthetische Bilder mit scharfen Kanten und Kontrast.
* Wenn Bilder Transparenz enthalten, verwenden Sie PNG, da JPG keine Transparenz unterstützt.

Als Best Practice in Bezug auf das Bildformat wird empfohlen, mit der gängigsten Einstellung `&fmt=JPG` zu beginnen.

## Best Practices für die Bildgröße {#best-practices-for-image-size}

Eine der häufigsten Aufgaben betrifft die dynamische Reduzierung der Bildgröße. Dabei wird die Größe angegeben sowie (optional), welcher Downsampling-Modus für die Verkleinerung des Bilds verwendet wird.

* Verwenden Sie `&wid=<value>` und `&hei=<value>` für die Bildgröße. Diese Parameter legen die Bildbreite automatisch entsprechend dem Seitenverhältnis fest.
* Verwenden Sie `&resMode=<value>`, um den für die Neuberechnung verwendeten Algorithmus zu steuern. Beginnen Sie mit `&resMode=sharp2`. Mit diesem Wert erreichen Sie die beste Bildqualität. Die Verwendung der Neuberechnung `value=bilin` ist zwar schneller, führt aber häufig zu Alias-Artefakten.

Verwenden Sie `&wid=<value>&hei=<value>&resMode=sharp2` als Best Practice für die Bildgröße. `&hei=<value>&resMode=sharp2`

## Best Practices für Bild-Scharfzeichnung {#best-practices-for-image-sharpening}

Das Scharfzeichnen von Bildern ist der komplexeste Aspekt bei der Steuerung von Bildern auf Ihrer Website und bei vielen Problemen. Weitere Informationen zur Funktionsweise von Scharfzeichnung und Unschärfemaske in Experience Manager finden Sie in den folgenden hilfreichen Ressourcen:

Das Whitepaper mit Best Practices für das [Scharfzeichnen von Bildern in Adobe Dynamic Media Classic](/help/assets/assets/sharpening_images.pdf), das auch für Experience Manager gilt.

<!--
To be reviewed and updated: Broken link.
See also [Sharpening an image with unsharp mask](https://helpx.adobe.com/photoshop/atv/cs6-tutorials/sharpening-an-image-with-unsharp-mask.html).
-->

Mit Experience Manager können Sie Bilder während der Aufnahme, Bereitstellung oder beides scharfzeichnen. Normalerweise sollten Sie Bilder jedoch nur mit einer Methode scharfzeichnen und nicht mit beiden. Das Scharfzeichnen von Bildern bei der Bereitstellung über eine URL liefert in der Regel die besten Ergebnisse.

Es gibt zwei Methoden zum Scharfzeichnen von Bildern:

* Einfaches Scharfzeichnen mit `&op_sharpen`. Nach der dynamischen Größenanpassung wird auf die endgültige Ansicht des Bildes eine einfache Scharfzeichnung angewendet. Diese Methode kann aber nicht vom Benutzer konfiguriert werden. &amp;op_sharpen nur bei Bedarf verwenden.
* Unscharf maskieren mit `&op_USM`. Es wendet Unschärfemasken an, einen Scharfzeichnungsfilter nach Industriestandard. Scharfzeichnen von Bildern mit Unschärfemaske gemäß den unten stehenden Richtlinien. Bei Verwendung der Unschärfemaske können Sie die drei folgenden Parameter steuern:

  * `&op_sharpen=amount,radius,threshold`

    * **[!UICONTROL *amount *]**(0-5, Stärke des Effekts)
    * **[!UICONTROL *radius *]**(0-250, Breite der „Scharfzeichnungslinien“ um das scharfgezeichnete Objekt, in Pixel gemessen)

    Beachten Sie, dass die Parameter `radius` und `amount` gegensätzliche Auswirkungen haben. Die Reduzierung von `radius` kann durch Erhöhung von `amount` kompensiert werden. Der Radius ermöglicht eine genauere Kontrolle, da mit einem niedrigeren Wert nur die Kantenpixel scharfgezeichnet werden, während mit einem höheren Wert mehr Pixel scharfgezeichnet werden.

    * **[!UICONTROL *threshold *]**(0-255, Sensitivität des Effekts)

          Dieser Parameter bestimmt, wie stark sich die scharfgezeichneten Pixel vom Umgebungsbereich unterscheiden müssen, damit sie als Kantenpixel eingestuft und vom Filter scharfgezeichnet werden. Mit dem Parameter **[!UICONTROL Schwellenwert]** können Sie übermäßiges Scharfzeichnen von Bereichen mit ähnlichen Farben, z. B. Hauttönen, vermeiden. Bei einem Schwellenwert von 12 werden beispielsweise leichte Variationen der Hauttonhelligkeit ignoriert, um kein „Rauschen“ zu erzeugen, trotzdem wird kontrastreichen Bereichen, z. B. wo Wimpern auf die Haut treffen, Kantenkontrast hinzugefügt.
      
      Weitere Informationen zum Festlegen dieser drei Parameter, einschließlich Best Practices für den Filter, finden Sie in den folgenden Ressourcen:

      Experience Manager-Hilfethema zum Scharfzeichnen von Bildern.

      Whitepaper mit Best Practices für das [Scharfzeichnen von Bildern in Adobe Dynamic Media Classic](/help/assets/assets/sharpening_images.pdf).

    * In Experience Manager können Sie auch einen vierten Parameter steuern: monochrome (0,1). Dieser Parameter bestimmt, ob eine Unschärfemaske auf jede Farbkomponente separat (mit dem Wert 0) oder auf die Bildhelligkeit/-intensität (mit dem Wert 1) angewendet wird.

Es wird empfohlen, mit dem Unschärfemasken-Parameter für den Radius zu beginnen. Sie können zu Beginn die folgenden Radiuseinstellungen verwenden:

* **[!UICONTROL Website]**: 0,2 – 0,3 Pixel
* **[!UICONTROL Fotodruck (250 – 300 ppi)]**: 0,3 – 0,5 Pixel
* **[!UICONTROL Offset-Druck (266 – 300 ppi)]**: 0,7 – 1,0 Pixel
* **[!UICONTROL Leinwanddruck (150 ppi)]**: 1,5 – 2,0 Pixel

Erhöhen Sie den Wert schrittweise von 1,75 auf maximal 4. Wenn das Scharfzeichnen immer noch nicht das gewünschte Ergebnis ist, erhöhen Sie den Radius um eine Dezimalinkrementierung und stellen Sie den Betrag erneut von 1,75 auf 4 ein. Wiederholen Sie diesen Vorgang nach Bedarf.

Belassen Sie die Einstellung des Parameters „monochrome“ auf 0.

### Best Practices für die JPEG-Komprimierung (`&qlt=`) {#best-practices-for-jpeg-compression-qlt}

* Dieser Parameter steuert die Qualität der JPG-Kodierung. Ein höherer Wert führt zu einer höheren Bildqualität, aber auch zu einer größeren Datei. Ein niedrigerer Wert dagegen bedeutet eine niedrigere Bildqualität, aber auch eine kleinere Datei. Der Bereich für diesen Parameter liegt zwischen 0 und 100.
* Um die Qualität zu optimieren, setzen Sie den Parameterwert nicht auf 100. Die Unterschiede zwischen einer Einstellung von 90 oder 95 und 100 sind fast nicht wahrnehmbar, aber die Einstellung 100 erhöht die Größe der Bilddatei unnötigerweise. Um die Qualität zu optimieren, aber zu vermeiden, dass die Bilddateien zu groß werden, setzen Sie daher den Wert `qlt=` auf 90 oder 95.
* Um für eine kleine Bilddateigröße zu optimieren, aber die Bildqualität auf einem akzeptablen Niveau zu halten, setzen Sie den Wert `qlt=` auf 80. Werte unter 70 bis 75 führen zu einer signifikanten Verschlechterung der Bildqualität.
* Als Best Practice empfiehlt sich, den Wert `qlt=` auf 85 festzulegen.
* Verwendung des Chroma-Flags mit `qlt=`.

  * Der Parameter `qlt=` verfügt über eine zweite Einstellung, mit der Sie das RGB-Chromatizitäts-Downsampling aktivieren (mit dem Wert `,1`) oder deaktivieren (mit dem Wert `,0`) können.
  * Beginnen Sie mit der Deaktivierung der RGB-Chromatizitäts-Downsampling (`,0`). Diese Einstellung führt in der Regel zu einer besseren Bildqualität, insbesondere für synthetische Bilder mit vielen scharfen Kanten und Kontrast.

Verwenden Sie als Best Practice für die JPG-Komprimierung `&qlt=85,0`.

## Best Practices für die Dimensionierung in JPEG (`&jpegSize=`) {#best-practices-for-jpeg-sizing-jpegsize}

jpegSize ist ein nützlicher Parameter. Verwenden Sie diese Option, um sicherzustellen, dass ein Bild eine bestimmte Größe nicht überschreitet. Dieser Parameter ist für die Bereitstellung an Geräten mit begrenztem Speicher vorgesehen.

* Dieser Parameter wird in Kilobyte (`jpegSize=&lt;size_in_kilobytes&gt;`) festgelegt. Sie definiert die maximal zulässige Größe für die Bildbereitstellung.
* Die Verwendung von `&jpegSize=` interagiert mit dem JPG-Komprimierungsparameter `&qlt=`. Wenn die JPG-Antwort mit dem angegebenen JPG-Komprimierungsparameter (`&qlt=`) nicht den Wert von „jpegSize“ überschreitet, wird das Bild mit dem definierten Wert für `&qlt=` zurückgegeben. Andernfalls wird `&qlt=` nach und nach reduziert, bis das Bild der maximal zulässigen Größe entspricht oder bis das System bestimmt, dass die Bildgröße nicht erreicht werden kann, und einen Fehler zurückgibt.

Legen Sie als Best Practice `&jpegSize=` fest und fügen Sie den Parameter `&qlt=` hinzu, wenn Sie JPG-Bilder an Geräte mit begrenztem Speicher bereitstellen.

## Zusammenfassung der Best Practices {#best-practices-summary}

Um eine hohe Bildqualität und kleine Dateien zu erreichen, wird als Best Practice empfohlen, mit der folgenden Kombination aus Parametern zu beginnen:

`fmt=jpg&qlt=85,0&resMode=sharp2&op_usm=1.75,0.3,2,0`

Diese Einstellungskombination sorgt in den meisten Fällen für hervorragende Ergebnisse.

Wenn das Bild weiter optimiert werden muss, können Sie die Schärfungsparameter (Unschärfemaske) schrittweise optimieren, indem Sie mit einem Radius von 0,2 oder 0,3 beginnen. Erhöhen Sie dann schrittweise den Betrag von 1,75 auf maximal 4 (entspricht 400 % in Adobe Photoshop). Prüfen Sie, ob das gewünschte Ergebnis erreicht wird.

Wenn die Scharfzeichnungsergebnisse noch immer nicht zufriedenstellend sind, erhöhen Sie den Radius in Dezimalschritten. Beginnen Sie den Wert bei jedem Dezimalschritt bei 1,75 und erhöhen Sie diesen schrittweise auf 4. Wiederholen Sie diesen Vorgang, bis Sie das gewünschte Ergebnis erzielen. Während die oben genannten Werte ein Ansatz sind, den Creative Studios validiert haben, können Sie mit anderen Werten beginnen und andere Ansätze verfolgen. Ob die Ergebnisse für Sie zufriedenstellend sind oder nicht, ist ein subjektives Thema; daher ist eine strukturierte Prüfung erforderlich.

Beim Experimentieren können die folgenden allgemeinen Vorschläge hilfreich sein, um Ihren Workflow weiter zu optimieren:

* Testen Sie verschiedene Parameter direkt über eine URL in Echtzeit.
* Denken Sie daran, dass Sie Dynamic Media-Bildverarbeitungsbefehle in einer Bildvorgabe zusammenfassen können. Eine Bildvorgabe ist ein Satz von URL-Befehlsmakros mit benutzerdefinierten Vorgabennamen wie `$thumb_low$` und `&product_high$`. Der benutzerdefinierte Vorgabenname in einem URL-Pfad ruft diese Vorgaben auf. Mit dieser Funktion können Sie Befehle und Qualitätseinstellungen für verschiedene Nutzungsmuster von Bildern auf Ihrer Website verwalten und die Gesamtlänge von URLs reduzieren.
* Experience Manager bietet außerdem erweiterte Möglichkeiten zur Optimierung der Bildqualität, z. B. Scharfzeichnung bei der Aufnahme. Bei erweiterten Anwendungsfällen, bei denen es Optionen gibt, die Rendering-Ergebnisse abzustimmen und zu optimieren, kann [Adobe Professional Services](https://business.adobe.com/de/customers/consulting-services/main.html) Ihnen mit kundenspezifischen Einblicken und Best Practices behilflich sein.

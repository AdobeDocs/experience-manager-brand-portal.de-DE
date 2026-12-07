---
title: Suchen von Assets in Brand Portal
description: Mit der Brand Portal-Suchfunktion können Sie mithilfe von Omnisearch schnell nach relevanten Assets suchen. Suchfilter helfen Ihnen dabei, Ihre Suche weiter einzugrenzen. Speichern Sie Ihre Suchvorgänge als Smart-Sammlungen für die Zukunft.
contentOwner: bdhar
content-type: reference
products: SG_EXPERIENCEMANAGER/Brand_Portal
topic-tags: SearchandPromote
exl-id: 7297bbe5-df8c-4d0b-8204-218a9fdc2292
TQID: 'https://experienceleague.adobe.com/KzFwzaIiTMjBh9fMsgu2MQWTAOaOAm-yMtEFnv0WvXU'
product_v2:
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: a45b1e7f-e65f-4cd3-be86-5cec5d9449ef
    internal-label: Content management
subfeature_v2:
  - id: e00c7c12-7035-41fe-ad76-1ec82c8c3f01
    internal-label: Brand Portal
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: ce44533e-8ec8-4e11-a9e9-78b0fe561832
    internal-label: Content structure
source-git-commit: 4cfa580ba79b189ec4bcef8003c66734aa465ba3
workflow-type: tm+mt
source-wordcount: '1369'
ht-degree: 52%
---
# Suchen von Assets in Brand Portal {#search-assets-on-brand-portal}

Mit der Brand Portal-Suchfunktion können Sie relevante Assets schnell mit der Omnisearch- und Facettensuche suchen, die Filter verwendet, um Ihre Suche weiter einzugrenzen. Sie können Elemente auf Dateien- oder Ordnerebene suchen und Ihre Suchergebnisse als Smart-Sammlungen speichern.

>[!NOTE]
>
>Brand Portal unterstützt keine Sammlungssuche mit Omnisearch.
>
>Sie können jedoch [Suchfilter zum Abrufen der Liste relevanter Sammlungen](#search-collection) verwenden.

## Suchen von Assets mithilfe von OmniSearch {#search-assets-using-omnisearch}

Gehen Sie wie folgt vor, um in Brand Portal nach Assets zu suchen:

1. Klicken Sie auf der Symbolleiste auf das Symbol **[!UICONTROL Suchen]** oder drücken Sie die **[!UICONTROL /]**-Taste (Schrägstrich), um Omnisearch zu starten.

   ![](assets/omnisearchicon-1.png)

1. Geben Sie in das Suchfeld einen Suchbegriff für die Assets ein, die Sie suchen möchten.

   ![](assets/omnisearch.png)

   >[!NOTE]
   >
   >* In Omnisearch sind mindestens 3 Zeichen erforderlich, damit Suchvorschläge angezeigt werden.
   >* Wenn Sie nach `mountain biking` suchen, gibt Omnisearch alle Assets in den Suchergebnissen zurück, für die sowohl `mountain` als auch `biking` in den Metadatenfeldern verfügbar sind. Zum Beispiel `mountain` im Feld `Title` und `biking` im Feld `Description`. Beide Begriffe müssen in den Metadatenfeldern verfügbar sein, damit sie in den Suchergebnissen angezeigt werden können. Omnisearch gibt das Asset jedoch in den Suchergebnissen selbst dann zurück, wenn im Metadatenfeld der Smart-Tags nur einer der beiden Begriffe verfügbar ist. Angenommen, ein Asset hat `mountain` als Smart-Tag, aber `biking` fehlt in einem anderen Metadatenfeld. Anschließend suchen Sie nach `mountain biking`. Omnisearch gibt das Asset weiterhin in den Suchergebnissen zurück. Dieser Workflow stellt sicher, dass Assets mit relevanten Tags nicht übersehen werden.

1. Select aus den entsprechenden Vorschlägen, die in der Dropdown-Liste angezeigt werden, um schnell auf relevante Assets zuzugreifen.

   ![](assets/assets-search-result.png)

   *Asset-Suche mit Omnisearch*

Weitere Informationen zum Suchverhalten bei mit Smart-Tags versehenen Assets finden Sie unter [Suchergebnisse und -verhalten verstehen](https://experienceleague.adobe.com/de/docs/experience-manager-65/content/assets/using/search-assets).

## Suche mithilfe von Facetten im Bereich „Filter“ {#search-using-facets-in-filters-panel}

Suchfacetten im Bedienfeld „Filter“ erhöhen die Granularität Ihres Sucherlebnisses und verbessern die Suchfunktion. Suchfacetten verwenden mehrere Dimensionen (Prädikate), mit denen Sie komplexe Suchvorgänge durchführen können. Sie können für eine zielgerichtetere Suche einfach einen Drilldown zur gewünschten Detailtiefe durchführen.

Wenn Sie beispielsweise nach einem Bild suchen, können Sie auswählen, ob Sie ein Bitmap- oder ein Vektorbild möchten. Sie können den Suchbereich weiter eingrenzen, indem Sie den MIME-Typ des Bildes in der Suchfacette Dateityp angeben. Wenn Sie nach Dokumenten suchen, können Sie auf ähnliche Weise das gewünschte Format festlegen, zum Beispiel PDF oder MS® Word.

![Bereich „Filter“ in Brand Portal](assets/file-type-search.png "Bereich „Filter“ in Brand Portal")

Das Bedienfeld **[!UICONTROL Filter]** enthält einige Standardfacetten, z. B. - **[!UICONTROL Pfad-Browser]**, **[!UICONTROL Dateityp]**, **[!UICONTROL Dateigröße]**, **[!UICONTROL Status]** und **[!UICONTROL Ausrichtung]**.
Sie können jedoch [benutzerdefinierte Suchfacetten hinzufügen](../using/brand-portal-search-facets.md) oder bestimmte aus dem Bedienfeld **[!UICONTROL Filter]** entfernen. Bearbeiten Sie einfach die Eigenschaften im zugrunde liegenden Suchformular. Siehe die Liste aller verfügbaren und verwendbaren [Suchprädikate in Brand Portal](../using/brand-portal-search-facets.md#list-of-search-predicates).

So können Sie mit den verfügbaren [Suchfacetten](../using/brand-portal-search-facets.md) die Filter auf Ihre Suche anwenden:

1. Klicken Sie auf das Symbol „Überlagerung“ und wählen Sie **[!UICONTROL Filter]**.

   ![](assets/selectorrail.png)

1. Wählen Sie im Bereich **[!UICONTROL Filter]** auf der linken Seite die entsprechenden Optionen aus, um die relevanten Filter anzuwenden.
Verwenden Sie beispielsweise die folgenden Standardfilter:

   * Nutzen Sie den **[!UICONTROL Pfadbrowser]** um Assets in einem bestimmten Verzeichnis zu suchen. Der Standardsuchpfad des Prädikats für Pfad-Browser ist `/content/dam/mac/<tenant-id>/`. Dieser kann durch Bearbeiten des Standard-Suchformulars konfiguriert werden.

   >[!NOTE]
   >
   >Für Benutzer ohne Administratorrechte zeigt der [!UICONTROL Pfad-Browser] im Bedienfeld [!UICONTROL Filter] nur die Inhaltsstruktur der Ordner (und der ihnen übergeordneten Ordner) an, die für sie freigegeben wurden.\
   >Administratoren können über den Pfadbrowser zu einem beliebigen Ordner in Brand Portal navigieren.

   * **[!UICONTROL Dateityp]**, um den Typ (Bild, Dokument, Multimedia, Archiv) der gesuchten Asset-Datei anzugeben. Darüber hinaus können Sie den Umfang Ihrer Suche einschränken. Geben Sie zum Beispiel den MIME-Typ (TIFF, Bitmap, GIMP-Bilder) für Bilder oder das Format (PDF oder MS® Word) für die Dokumente an.
   * **[!UICONTROL Dateigröße]**, um nach Assets basierend auf ihrer Größe zu suchen. Sie können die untere und obere Grenze für den Größenbereich angeben, um Ihre Suche einzuschränken und die Maßeinheit für die Suche anzugeben.
   * **[!UICONTROL Status]**, um basierend auf dem Asset-Status, z. B. Genehmigung (Genehmigt, Änderung angefordert, Abgelehnt, Ausstehend) und Ablauf, nach Assets zu suchen.
   * **[!UICONTROL Durchschnittliche Bewertung]**, um nach Assets, basierend auf ihrer Bewertung, zu suchen.
   * **[!UICONTROL Ausrichtung]**, um nach Assets, basierend auf ihrer Ausrichtung (horizontal, vertikal, quadratisch), zu suchen.
   * **[!UICONTROL Stil]**, um basierend auf dem Stil (farbig, einfarbig) der Assets nach Assets zu suchen.
   * **[!UICONTROL Videoformat]**, um basierend auf dem Format von Video-Assets (DVI, Flash, MPEG4, MPEG, OGG Theora, QuickTime, Windows Media, WebM) nach Video-Assets zu suchen.

   Sie können im Bedienfeld „Filter“ [benutzerdefinierte Suchfacetten](../using/brand-portal-search-facets.md) verwenden, indem Sie das zugrunde liegende Suchformular bearbeiten.

   * Mit dem **[!UICONTROL Eigenschaftsprädikat]** können Sie bei Verwendung im Suchformular nach Assets suchen, die mit einer Metadateneigenschaft übereinstimmen, der das Prädikat zugeordnet ist.\
     Wenn beispielsweise das Eigenschaftsprädikat `jcr:content/metadata/dc:title` zugeordnet ist, können Sie Assets auf Grundlage ihres Titels suchen.\
     Das [!UICONTROL Eigenschaftsprädikat] unterstützt die Textsuche nach Folgendem:

     **Teilsätze**
     Um die Asset-Suche mithilfe teilweiser Sätze im Eigenschaftsprädikat zuzulassen, aktivieren Sie im Suchformular das Kontrollkästchen **[!UICONTROL Teilsuche]**. Mit dieser Methode können Sie nach den gewünschten Assets suchen, auch wenn Sie nicht die genauen Wörter oder Ausdrücke angeben, die in den Asset-Metadaten verwendet werden.

     >[!NOTE]
     >
     > Brand Portal unterstützt die folgenden Felder für die Teilsuche:
     >
     >* `jcr:content/metadata/dc:title`
     >* `jcr:content/jcr:title`
     >* `jcr:content/metadata/dc:format`

     Sie haben folgende Möglichkeiten:
     * Geben Sie ein Wort im Suchbegriff in der Facette im Bedienfeld Filter an. Wenn Sie beispielsweise nach dem Begriff **klettern** suchen (und das Eigenschaftsprädikat der Eigenschaft `dc:title` zugeordnet ist), werden alle Assets mit dem Wort **klettern** im Titelsatz zurückgegeben.
     * Geben Sie einen Teil des Wortes ein, das im Suchbegriff vorkommt, und füllen Sie die Lücken mit dem Platzhalterzeichen (&#42;).
       Zum Beispiel die Suche nach:
       * **klettern&#42;** alle Elemente zurück, deren Titelphrase Wörter enthält, die mit der Zeichenfolge „klettern“ beginnen.
       * **&#42;klettern** gibt alle Elemente zurück, deren Titelphrase Wörter enthält, die mit den Zeichen „klettern“ enden.
       * **&#42;klettern&#42;** gibt alle Elemente zurück, deren Titelphrase Wörter enthält, die die Zeichenfolge „klettern“ enthalten.

     **Text ohne Unterscheidung von Groß- und Kleinschreibung**
     Sie können die Suche ohne Unterscheidung von Groß- und Kleinschreibung im Eigenschaftsprädikat zulassen. Aktivieren Sie einfach das Kontrollkästchen **[!UICONTROL Groß-/Kleinschreibung ignorieren]** im Suchformular. Standardmäßig wird bei der Textsuche im Eigenschaftsprädikat zwischen Groß- und Kleinschreibung unterschieden.

   >[!NOTE]
   >
   >Nach Aktivierung des Kontrollkästchens **[!UICONTROL Teilsuche]** wird **[!UICONTROL Groß-/Kleinschreibung ignorieren]** standardmäßig aktiviert.

   ![](assets/wildcard-prop-1.png)

   Die Suchergebnisse werden entsprechend den angewendeten Filtern zusammen mit der Anzahl der Suchergebnisse angezeigt.

   ![](assets/omnisearch-with-filters.png)

   Asset-Suchergebnis mit der Anzahl der Suchergebnisse.

1. Sie können einfach zu einem Element in den Suchergebnissen navigieren und mit der Schaltfläche „Zurück“ in Ihrem Browser zum selben Suchergebnis zurückkehren, ohne die Suchanfrage erneut starten zu müssen.

## Speichern Sie Ihre Suchen als Smart-Sammlung {#save-your-searches-as-smart-collection}

Sie können die Sucheinstellungen als Smart-Sammlung speichern, um dieselbe Suche schnell wiederholen zu können, ohne dieselben Einstellungen später wiederholen zu müssen. Sie können jedoch keine Suchfilter in einer Sammlung anwenden.

So speichern Sie die Sucheinstellungen als Smart-Sammlung:

1. Klicken Sie auf **[!UICONTROL Smart-Sammlung speichern]** und geben Sie einen Namen für die Smart-Sammlung an.

   Damit die Smart-Sammlung von allen Benutzern verwendet werden kann, aktivieren Sie die Option **[!UICONTROL Öffentlich]**. Eine Meldung bestätigt, dass die Smart-Sammlung erstellt und zur Liste der gespeicherten Suchen hinzugefügt wurde.

   >[!NOTE]
   >
   >Sie können Benutzerinnen und Benutzer ohne Administratorrechte daran hindern, Smart-Sammlungen öffentlich zu machen, um zu vermeiden, dass im Brand Portal des Unternehmens eine große Anzahl öffentlicher Smart-Sammlungen von Benutzerinnen und Benutzern ohne Administratorrechte erstellt wird. Unternehmen können die Konfiguration **[!UICONTROL Erstellung öffentlicher Smart-Sammlungen zulassen]** in den **[!UICONTROL Allgemeinen]** Einstellungen im Admin-Tools-Bereich deaktivieren.

   ![](assets/save_smartcollectionui.png)

1. Um die Smart-Sammlung unter einem anderen Namen zu speichern, aktivieren oder deaktivieren Sie das Kontrollkästchen **[!UICONTROL Öffentlich]** und klicken Sie auf **[!UICONTROL Smart-Sammlung bearbeiten]**.

   ![](assets/edit_smartcollection.png)

1. Wählen Sie im Dialogfeld **[!UICONTROL Smart-Sammlung bearbeiten]** die Option **[!UICONTROL Speichern unter]** aus und geben Sie einen Namen für die Smart-Sammlung ein. Klicken Sie auf **[!UICONTROL Speichern]**.

   ![](assets/saveas_smartsearch.png)


## Suchsammlung {#search-collection}

OmniSearch wird für Sammlungen nicht unterstützt. Sie können jedoch Suchfilter anwenden, um die relevanten Sammlungen aus der Oberfläche [!UICONTROL Sammlungen] aufzulisten.

Klicken Sie in der Oberfläche [!UICONTROL Sammlungen] auf das Überlagerungssymbol, um den Filterbereich in der linken Leiste zu öffnen. Wenden Sie einzelne oder mehrere Suchfilter aus den verfügbaren Filtern an (`modified date`, `access type` und `tags`). Es wird die relevanteste Gruppe von Sammlungen basierend auf den angewendeten Filtern aufgelistet.

![](assets/collection-search.png)

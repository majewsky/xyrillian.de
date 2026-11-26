Wir lesen "Dinge des Alltags" (im englischen Original "The Design of Everyday Things") von Donald A. Norman (Ingenieur und Designer, hat in den 1990ern bei Apple den Begriff "User Experience (UX)" geprägt). Xyrill und ttimeless haben beide die überarbeitete Neufassung von 2013 in englischer Sprache gelesen.

- Vorbemerkung: MMM hatten wir bei archive.org gelesen, DoET hingegen hat Xyrill damals in der Unibibliothek gefunden -> Shoutout an Bibliotheken

- aus dem Vorwort:
    - "Dies ist ein Einsteigerpaket für gutes Design. Es ist darauf ausgelegt, für jeden unterhaltsam und informativ zu sein: Laien, Techniker, Designer und Nichtdesigner. \[...] wir sind alle Designer in dem Sinne, dass wir alle unser Leben, unsere Räumlichkeiten und unsere Vorgehensweisen bewusst gestalten. \[...] Ein Ziel dieses Buches ist es, Ihnen Kontrolle über die Produkte in Ihrem Leben zurückzugeben: zu wissen, wie man gut nutzbare und verständliche Produkte wählt, und wie man diejenigen ausbessert, die es nicht sind."
        - Beispiel für "wir sind alle Designer unseres Lebens": Xyrill hat in der Vorbereitung viel zu viel Notizen gemacht, als er das Buch am Schreibtisch las -> Wechsel zum Lesen auf die Couch, damit neue Notizen etwas mehr Aufwand erfordern
    - "Gutes Design ist tatsächlich sehr viel schwerer zu bemerken als schlechtes Design, unter anderem weil gute Designs so gut zu unseren Bedürfnissen passen, dass das Design selbst unsichtbar wird und sich uns andient, ohne selbst Aufmerksamkeit auf sich zu ziehen."
        - vgl. Xyrills Definition von Infrastruktur ("wenn Leute unermüdlich daran arbeiten, dass nichts passiert")
        - vgl. Name und Intention des Podcasts [99% Invisible](https://99percentinvisible.org/about/the-show/)

- Design kann nicht nur bei komplexer Technologie scheitern, sondern schon bei Türen [(Bildbeispiel)](https://web.archive.org/web/20190911174516/http://1000awesomethings.com/wp-content/uploads/2010/09/what-do-you-do.jpg)
    - Norman erzählt amüsante Beispiele, unter anderem die "Kaffeekanne für Masochisten" vom Coverbild
    - unterliegendes Prinzip: "Eliminiere den Begriff 'menschliches Versagen'."
        - falsche Bedienung oft genug deswegen, weil das Produkt schlecht designt ist
        - Designer sollten davon ausgehen, dass alle Bedienfehler ihre eigene Schuld sind
        - mindestens sollten Produkte darauf ausgelegt sein, dass Menschen fehlbar sind (vgl. aktuelle Diskussion darum, wie man nichtdeterministische Chatbots in zuverlässige Abläufe einbetten kann)

- praktisches Prinzip: Wissen im Kopf vs. in der Welt abspeichern
    - als Teil von Produktdesign: Bedienungsanleitung ist nicht notwendig, wenn die Verwendung des Produktes aus seiner Benutzeroberfläche offensichtlich ist (z.B. Mikrowellenofen mit einem Drehrad für Leistung und einem für Zeit vs. Ofen mit 20 Knöpfen) -> Wissen in der Welt statt im Kopf
    - aber: Wissen im Kopf ist schneller (vgl. Tippen mit 10-Finger-System vs. Adler-Suchmethode)
    - als Teil des Alltagsablaufs: z.B. am Abend den Wäscheständer aufstellen als Erinnerung, dass am Morgen gewaschene Wäsche aufzuhängen ist

- Grundkonzept 1: **Entdeckbarkeit** ("Discoverability")
    - vgl. wie Xyrill erst nach mehreren Jahren gelernt hat, dass die iOS-Kalender-App eine Wochenansicht hat
    - Positivbeispiel: klassische UI-Menüs, wo bei den Einträgen auch die Tastenkürzel dabeistehen -> gute Entdeckbarkeit für neue Nutzer, aber Lernpotential für Power User
    - "Viele Produkte entziehen sich unserem Verständnis einfach deswegen, weil sie zu viele Funktionen und Regler haben."
        - vgl. Mikrowellenöfen
        - vgl. Steuererklärung (Dark Pattern?)

- Grundkonzept 2: **Feedback**
    - menschliches Handeln im Alltag basiert auf kontinuierlichem, sofortigem Feedback
        - z.B. Ergreifen eines Glases deutlich schwerer, wenn man nicht hingucken darf/kann
        - man stelle sich vor, wenn man die eigenen Handbewegungen nur mit einer Sekunde Verzögerung sehen würde...
    - UX-Negativbeispiel: Nutzer, die denselben Knopf zig-mal drücken (z.B. den Anforderungsknopf einer Fußgängerampel), weil das System seinen internen Zustand nicht ordentlich signalisiert
    - auf dem anderen Ende des Spektrums: so viel unnützes Feedback (z.B. Piepen bei jedem Knopfdruck), dass der Nutzer lernt, Feedback zu ignorieren, selbst wenn es dann mal wichtig ist

- Grundkonzept 3: **konzeptionelles Modell** eines Produktes, anhanddessen man seine Verhaltensweisen, Bedienungsmuster und Fehlerzustände nachvollziehen kann
    - Gegenrede zu RTFM: von Programmierern oder Ingenieuren designte Produkte haben oft ein starkes konzeptionelles Modell (z.B. [die Objekt-Datenbank bei Git](https://shafiul.github.io/gitbook/1_the_git_object_model.html)), kommunizieren dies aber dem Nutzer nicht ordentlich
    - bei Alltagsgegenständen wie einer Schere meist kein Problem, aber bei komplexen Maschinen und bei Software Trennung zwischen dem konzeptionellen Modell im Kopf des Designers (das sich im Design, Handbuch etc. niederschlägt) und dem im Kopf des Nutzers (das aus dem Design, Handbuch etc. abgeleitet wird)
    - vgl. warum Xyrill beim Lernen neuen Frameworks lieber bei der konzeptionellen Basis anfängt als bei Hands-On-Beispielen (Anekdote zur Lernerfahrung mit React bei Xyrill und bei einem Kollegen)
    - vgl. warum man in der Fahrschule lernt, wie Motoren funktionieren (und warum das heute kaum noch hilfreich ist)
    - aber: Modell muss auch der Realität entsprechen und darf insbesondere im Fehlerfall nicht versagen (vgl. browserbasierte Anwendungen, die sich verhalten wie lokal installierte Anwendungen... bis das Internet oder der Server ausfällt und bizarre Zustände eintreten)

- Grundkonzept 4: **Affordances** ("Aufforderungs-/Angebotscharakter")
    - Definition: ein Verhältnis zwischen einem Objekt und seinem Nutzer (z.B. ein Stuhl "fordert auf" zum Sitzen bzw. "erlaubt" Sitzen, indem er eine Sitzfläche hat; er erlaubt außerdem z.B. je nach Stärke des Nutzers das Tragen oder evtl. das Stapeln)
    - problematisches Beispiel: Glas erlaubt Hindurchsehen, aber erlaubt keine Passage, was bei Unachtsamkeit zu Verletzungsrisiko führt
    - Problem: nicht alle Affordances treffen auf alle Nutzer zu (z.B. Knopf auf dem Bildschirm zum Auslösen einer Aktion problematisch für Nutzer ohne Hände oder mit vollen Händen)
        - vgl. STP081/083/085 zu Barrierefreiheit

- Grundkonzept 5: **Kennzeichen** ("Signifiers")
    - Definition: etwas, das dem Nutzer eine (evtl. anderweitig unsichtbare) Affordance kommuniziert (entweder die Affordance selbst, oder ein Symbol mit dem entsprechenden Kommunikationseffekt)
    - Türbeispiel von vorhin: ein Griff ist ein Kennzeichen für eine Tür, die Ziehen erlaubt; Griff plus Beschriftung "Push" sind zwei widersprüchliche Kennzeichen
    - in digitalen UIs: Darstellung von Knöpfen als dreidimensionale Objekte, um Anklick-/Antippbarkeit zu signalisieren (seit "Flat Design" aus der Mode gekommen...)
    - Signifiers als (unbewusste) Werkzeuge, mit denen wir das **konzeptionelle Modell** der **Affordances** bauen

- Grundkonzept 6: **Beschränkungen** ("Constraints")
    - Definition: Aspekte des Designs, die dem Benutzer erlauben, "Wissen aus der Welt" zu extrahieren
    - physische Beschränkungen: z.B. Stecker passen nur in die passenden Buchsen, z.B. Dateiauswahldialoge erlauben nur unterstützte Formate (eine TXT-Datei passt nicht in ein PNG-förmiges Loch), z.B. Tür ohne Griff kann nur gedrückt und nicht gezogen werden
        - Gegenbeispiel: Stecker mit unklarer Orientierung (vgl. USB-A vs. USB-C)
    - kulturelle Beschränkungen: z.B. Grün heißt Fahren und Rot heißt Anhalten, z.B. Schlüssel werden mit der glatten Seite des Bartes nach oben eingeführt, z.B. warum wir uns in einem unbekannten Restaurant zurechtfinden
        - Gegenbeispiel: alle Verwirrung über Etiquette betreffend neue Geräte (z.B. ist es akzeptabel, Smart Glasses in der Öffentlichkeit zu tragen?)
    - semantische Beschränkungen: z.B. ein Regenschirm ist nach oben zu richten, nicht nach unten
    - logische Beschränkungen: z.B. wenn man nach der Reparatur alles zusammensetzt und Teile übrig bleiben, hat man was falsch gemacht
        - enthält auch vordefinierte Abfolgen von Schritten: z.B. das Fahren eines Autos erfordert das Drehen des Zündschlosses, z.B. Fahren einer Lokomotive erfordert regelmäßiges Drücken des Totmannschalters, z.B. Schließen eines Programmes führt bei ungesicherten Änderungen zu Nachfrage

- Grundkonzept 7: **Mappings** ("Abbildungen/Zuordnungen")
    - Definition: Arrangement von Bedienmöglichkeiten entsprechend eines konzeptionellen Modells
    - Beispiel eines räumlichen Mappings: [Bedienpanel eines Krankenhausbettes](https://img.medicalexpo.com/images_me/photo-g/67993-14886809.jpg)
    - sinnvolle Mappings können je nach Nutzer unterschiedlich sein, vgl. Scrollrichtung beim Mausrad oder Touchpad
    - hieraus auch Ableitung vieler klassischer Regeln für UI-Design, die sich auf Gruppierung und visuelle Hierarchie beziehen

- Normans stärkste Position: "menschliches Versagen" als Fehlerursache ist fast immer Bullshit, das eigentliche Problem ist schlechtes Design
    - z.B. [fehlerhafte Warnung vor Nuklearschlag auf Hawaii 2018](https://en.wikipedia.org/wiki/2018_Hawaii_false_missile_alert), weil der zuständige Bediener die Menüeinträge für echten Alarm und Testalarm verwechselt hat -> Warum war diese Verwechselung möglich? -> schlechtes Design
    - menschliches Versagen ist natürlich nicht vollständig auszuschließen, aber im Post-Mortem nach schlechtem Design suchen ist produktiver als die Hände in die Luft zu werfen oder Sündenböcke zu suchen
        - Norman fordert dementsprechend auch eine positive Fehlerkultur, indem das aktive Anhalten und Analysieren von ungewöhnlichen Situationen honoriert wird (vgl. [Toyota-Produktionssystem](https://de.wikipedia.org/w/index.php?title=Toyota-Produktionssystem&oldid=268327586))
    - "Physische Beschränkungen werden von Designern gut verstanden; mentale Beschränkungen sind größtenteils unverstanden." -> Parallele zu Stigmatisierung psychischer Krankheiten
    - vgl. [CWE-655: Unzureichende Psychologische Akzeptabilität](https://cwe.mitre.org/data/definitions/655.html) aus STP080
    - praktisches Werkzeug: Checklisten -> vgl. Winken beim VOC, vgl. [Shisa Kanko (Zeigen und Nennen)](https://de.wikipedia.org/w/index.php?title=Shisa_kanko&oldid=245939559), vgl. Xyrills Star-Trek-Anekdote
    - Norman führt weiter eine umfangreiche Klassifikation von Kategorien menschlicher Fehler ein, die wir hier (wie vieles andere, z.B. das ganze Kapitel zu Design Thinking) aus Platzgründen auslassen

- zum Stil des Buches:
    - regelmäßige Oszillation zwischen Lehrbuchcharakter (Einführungen von Terminologien und Klassifikationen) und Tiraden auf schlecht designte Alltagsgegenstände
    - teilweise etwas aus der Zeit gefallene oder im deutschen Kontext unpassende Alltagsbeispiele (z.B. Verbindungsgeräusche im Festnetztelefon als Beispiel für Soundfeedback) -> vllt. müssen wir als nächstes [Die Verkrempelung der Welt](https://de.wikipedia.org/w/index.php?title=Die_Verkrempelung_der_Welt&oldid=264276839) lesen
    - Xyrill (als Nichtautofahrer) ist besonders aufgefallen, wie viele der Praxisbeispiele mit Autos und dem Straßenverkehr zu tun haben
    - aber: selbst wenn die Beispiele nicht resonieren, fallen einem doch immer sofort zig Beispiele aus der eigenen Erfahrung ein, die die vorgestellten Prinzipien untermauern
        - in diesem Sinne ist das Buch zeitlos: Technologie ändert sich, aber die menschliche Psychologie bleibt gleich

- Abendgedanken 1: Design als Spannungsfeld verschiedener Anforderungen
    - hier besprochen: muss gut/angenehm bedienbar sein
    - aber auch: muss zuverlässig sein, muss einen großen Funktionsumfang haben, muss kostengünstig herstellbar sein, muss schnell auf den Markt, muss auf dem Markt bestehen, etc.
    - vgl. wie Xyrill (auf Arbeit u.a. befasst mit Nutzungsmessung für Abrechungszwecke) ständig Technikern erklären muss, dass die ganzen tollen neuen Features nichts nützen, wenn sie nicht abgerechnet werden können

- Abendgedanken 2: "Dieselbe Technologie, die unser Leben vereinfacht, indem sie in jedem Gerät immer mehr Funktionen anbietet, verkompliziert gleichermaßen das Leben, indem das Gerät schwieriger zu erlernen und schwieriger zu benutzen wird. Dies ist das Paradox der Technologie und die Herausforderung des Designers."
    - Menschen können nur soundso viel mentale Komplexität vertragen; und das hier ist definitiv nicht die Art von Welt, auf die uns die Evolution vorbereitet hat
    - die Vereinfachung der "Dinge des Alltags" ist auch ein Akt des Widerstandes, damit wir unsere mentale Kapazität den Dingen widmen können, die uns wirklich wichtig sind

- ttimeless` Podcastempfehlungen:
    - [Deutschlandfunk Hörspielfeed](https://www.hoerspielundfeature.de/hoerspiel-102.html)
        - Hit and miss, je Episode reinhören und entscheiden
        - ["Menschen im Hotel"](https://www.hoerspielundfeature.de/menschen-im-hotel-folge-1-100.html)
        - ["Peymannbeschimpfung"](https://www.hoerspielundfeature.de/peymannbeschimpfung-106.html)
        - ["Philipp Lahm - Hörspiel über das duchschnittliche Leben"](https://www.hoerspielundfeature.de/philipp-lahm-hoerspiel-ueber-das-durchschnittliche-leben-100.html)
        - ["Das Orakel spricht" nach der Graphic Novel von Liv Stömquist](https://www.deutschlandfunk.de/das-orakel-spricht-trailer-100.html)
    - [Wild Wild Web - Geschichten aus dem Internet](https://www.br.de/radio/bayern2/radiodoku-104.html)
    - [I`m sorry, Dave](https://im-sorry-dave.podigee.io/)
    - [Unter dem Gras darüber | 100 Jahre erlebte Geschichte](https://www.hr2.de/podcasts/hoerspiel/unter-dem-gras-darueber/)

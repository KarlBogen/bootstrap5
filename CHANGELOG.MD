UNRELEASED


- Passwort abfragen, wenn Kunde E-Mailadresse wechselt
- Admin Account-Mails werden ohne Passwort gesendet
- Link "Passwort ändern" in Bestell-Mails entfernt
- Button "Abbrechen" bei Offline-Anmeldung hinzugefügt
- Newsletter abmelden, wenn Kundenkonto gelöscht wird
- Zeitstempel des Passworts für Abgleich mit ID hinzugefügt
- neues Kundenlogin hinzugefügt
- PostLink() - Sicherheitsabfrage hinzugefügt
- Impressum Link anzeigen wenn Shop offline
- installationsspezifischer Name für Sitzungs-Cookies möglich
- Kein Tracking und Cookie Consent Banner wenn Shop offline
- Smarty Modifier "versioning" für logo.gif hinzugefügt - neu in Shopversion 3.4.0
- SSL-Check aus Template entfernt
- Kunden-E-Mail-Verifizierung
- Klarna integriert lt. Shopversion 3.4.0
- Umstellung auf neuen Compactor in Shopversion 3.4.0


1.2.7 [12.12.2026]
- $_POST-Array kontrollieren (Kundenerinnerung, Billiger gesehen, Frage zum Artikel)
- Captcha für Gäste-Downloadlink
- Gutscheincode nur einmal gutschreiben
- Sitzungscookie bei jeder Anmeldung erneuern
- Ajax-Abfragen zusätzlich sichern
- Doppelte Anführungszeichen in Template-Textausgaben korrigieren (Modifier hinzugefügt)
- Kundendaten decodiert ausgeben
- Boxen Bewertungen und Angebote nur anzeigen, wenn Auswahlpool größer 0 ist
- Bestandsprüfung Warenkorbbox
- Update Bootstrap-Framework von 5.3.8 zu 5.3.9
- Produktinfoansicht - zusätzliche Bilder hatten keinen src
- Alert Nachricht verändert
- Start "jquery.viewer.js" an Shopversion 3.3.1 angepasst
- Absolute URL zum Herstellerbild
- Hersteller Box - SQL-Query stoppt bei erstem Produkttreffer
- Modul Widerrufsformular Templateanpassung Shopversion 3.3.1
- EU-Gewährleistung und GARAN-Label Mail-Templates aktualisiert
- BS5-Konfiguration einen Schalter zur Steuerung (Label-Vollbild im Checkout anzeigen - nein, oben oder unten) hinzugefügt
- noRiddle's Vollbildanzeige "Gesetzliche Gewährleistung" in Bestellbestätigung hinzugefügt (danke dafür)
- Update verschiedene Templatedateien "source/boxes"
- Update Templatedatei xtc_show_category.inc.php
- EU-Gewährleistung und GARAN-Label hinzugefügt
- Update OIL.js v1.55
- Widerruf in Bestellhistorie hinzugefügt
- Update PayPal für ApplePay und GooglePay
- Modul Widerrufsformular v1.03 - Update der Templatedateien
- kleiner Anpassungen für Shopversion 3.3.1

1.2.6 [18.08.2026]
- Kundenerinnerung - neue Funktion - Aktivierungsmail an "nicht aktivierte" Kunden erneut senden
- Kundenerinnerung - Variablen falsch benannt, dadurch fehlen Einträge in der Erinnerungsliste - behoben
- doppelt definierte autocomplete-Attribute bei Adresseingaben entfernt - Danke Stefan (aquacomputer)
- Altcha Captcha wurde bei Modulen "Frage zum Artikel" und "Billiger gesehen" nicht angezeigt - behoben

1.2.5 [24.06.2026]
- Pull requests on GitHub by flth - fix double classes
- Pull requests on GitHub by flth - fix unitialized variable
- Pull requests on GitHub by flth - Unify name of variable across all files
- Liefer- und Rechnungsadresse können im Checkout nicht seperat geändert werden
- JS-Konsoleneintrag bei hc-offcanvas-nav in Bootstrap Modal
- Leerzeichen fehlte nach "Lieferzeit:" bei eingeschalteter HTML-Komprimierung
- "stylesheet.css" entfernt
- Template "bootstrap5a" - Trennlinie im Kategoriemenü geringfügig verändert
- Widerrufsformular - Sternchen bei notwendige Informationen fehlte - behoben
- Modul Kundenerinnerung - in der Erinnerungsliste wird die Anzahl der Einträge gesplittet
- Modul Kundenerinnerung - in der Empfängerliste wird die Anzahl der aktuellen Erinnerungen angezeigt


1.2.4 [06.05.2026]
- neue Funktion im Modul Kundenerinnerung - ältere nicht aktivierte E-Mail-Adressen können einfacher entfernt und die Erinnerungsliste aktualisiert werden
- Update Templatedateien für Systemmodul "Widerrufsformular"
- AGI_REDUCE_CART angepasst an Attribut Kombinationen Verwaltung
- Kategoriedropdown im Suchfeld wird auf kleinen Bildschirmen ausgeblendet
- Update scssphp zu Version 2.1.0
- HC Off-canvas Nav - CSS und JS verändert
- Hinweis für Widerruf-Button im Template Manager ergänzt
- Attribut "title" in account-Dateien ergänzt

1.2.3 [30.03.2026]
- HC Off-canvas Nav ersetzt Mmenu Light - jetzt tastaturbedienbar
- Mmenu Light entfernt
- Skip Links in index.html Lighthouse SEO-optimiert
- Button "Go2Bottom" hinzugefügt
- Undefined array key "products_quantity" in includes/modules/product/customers_remind.php - behoben
- Templatedateien source/inc/xtc_show_content.inc.php für Systemmodul "Widerrufsformular" geändert
- Templatedateien für Systemmodul "Widerrufsformular" hinzugefügt
- einheitliche Formatierung - Tab entspricht zwei Leerzeichen
- Templatedateien Merkzettel - IF-Abfragen verändert
- kleine CSS-Klassen-Änderungen an Templatedateien

1.2.2 [09.03.2026]
- Sitemapfehler im Template "bootstrap5a" - behoben

1.2.1 [05.03.2026]
- Kategoriemenü Bootstrap5a - Fehler beim Ajax-Nachladen von Unterketagorien behoben
- Screenreader Sprungmenü angepasst
- W3C valide Off-Canvas-Überschriften
- Produkt-Infoansicht - Berechnung Bildgröße der weiteren Produktbilder angepasst
- Spaltenabstand bei Rezensionen leicht geändert

1.2.0 [26.02.2026]
- E-Mail bei neuer Kundenrezension erhalten - im Template Manager einstellbare, neue Option
- Anpassung Kundenbewertungen an Praxistipp Händlerbund
<br> -- Weitere Informationen zur Omnibus-Richtlinie (Links zu haendlerbund.de)
<br> --- https://ohn.haendlerbund.de/recht/politik-gesetze/136371-echtheit-kundenrezensionen-shop-pruefen
<br> --- https://ohn.haendlerbund.de/recht/rechtsfragen/hinweis-echtheit-bewertungen-vermeidest-aerger
  Anmerkung: Hinweistexte sind in lang_german.section Abschnitt "reviews" zu bearbeiten
- Button "Bearbeiten" im Systemmodul hinzugefügt
- Hinweis Kundenerinnerungsliste in Ansicht "Produkt bearbeiten" jetzt auch bei einem Eintrag sichtbar
- Sprachkonstante "BS5_CUSTOMERS_REMIND_MINSTOCK_INFO" geändert
- Menüaufbau Kategoriemenü optimiert
- Sprungmarken für Barrierefreiheit bootstrap5a angepasst
- Lighthouse SEO-Kriterien verändert - Verlinkungen angepasst

1.1.19 [30.01.2026]
- Update zu Shopversion 3.3.0
- Links ohne HREF einheitlich gestaltet
- Templatedateien für Attribute / Optionen verändert (Anzeige FULL_PRICE)
- Fehler Lagerampel im Merkzettel - behoben
- Fehler in der Listensicht CSS Produkt- und Attributlagerampel - behoben
- Leerzeichen bei Lieferzeit fehlte bei eingeschalteter Komprimierung - behoben

1.1.18 [19.12.2025]
- Update zu Shopversion 3.2.0
- Schreibfehler in define.php - behoben
- Fehlermeldung durch SMARTY_MODIFIER_IMGSIZE, wenn Modul Timestamp für Artikelbilder aktiviert ist - behoben
- ist kein Artikelbild 1 gespeichert wird das erste weitere Artikelbild (falls vorhanden) eingesetzt
- Änderung an Templatedateien "product_info..."
- JavaScript Fehlermeldung viewer.js, wenn kein Artikelbild 1 gespeichert ist - behoben
- Änderung an Systemmoduldatei

1.1.17 [04.11.2025]
- Update Bootstrap-Framework von 5.3.6 zu 5.3.8
- im Template Manager einstellbare, neu hinzugefügte Optionen
<br> --- CSS-Animation hinzugefügt, damit werden Bilder beim Überfahren mit der Maus leicht skaliert / vergrößert
<br> --- JavaScript scroll-entrance.js hinzugefügt, damit werden einzelne Abschnitte animiert sobald sie in den sichtbaren Bereich kommen

1.1.16 [24.09.2025]
- Update zu Shopversion 3.1.6
- JavaScript "Bitte wählen" und "price Updater" verändert - betrifft Produkt-Optionen-Templatedateien

1.1.15 [01.08.2025]
- Update zu Shopversion 3.1.5
- Versionsnummer wird in der Tabelle "configuration" gespeichert
- Cookie Consent Popup-Links geändert zu rel="nofollow"
- Modul Kundenerinnerung aktualisiert
<br> --- aus der Erinnerungsliste kann direkt eine Erinnerung versandt werden
<br> --- Zusätzlich wird beim Produkt eine Info angezeigt, sobald sich mehrere Kunden in die Erinnerungsliste eingetragen haben
<br> --- Benachrichtigung ab prozentualem Mindestlagerbestand hinzugefügt
<br> --- Mailversand als "geplante Aufgabe" hinzugefügt
<br> --- Frontendtexte "Kundenerinnerung" in "Produkterinnerung" umbenannt

1.1.14 [26.06.2025]
- Automatische Attribute Preisberechnung und "Bitte wählen" aktualisiert
- Hinweis "Neue Einstellungen sind hinzugekommen..." wurde nicht ausgeblendet - behoben

1.1.13a [29.05.2025]
- Update Bootstrap-Framework zu Version 5.3.6
- Update PHP-Sass-Compiler zu Version 2.0.1
- alte Version des Sass-Compilers (für PHP-Version kleiner 8.1) wieder hinzugefügt

1.1.13 [26.05.2025] Release entfernt
- Update Bootstrap-Framework zu Version 5.3.6
- Update PHP-Sass-Compiler zu Version 2.0.1

1.1.12 [15.05.2025]
- Update zu Shopversion 3.1.4

1.1.11 [14.05.2025]

- PayPal-Button in Box Cart aktualisiert
- Captcha - Eingabelänge korrigiert
- Modul-Preisaktualisierung - JavaScript angepasst
- kleinere Änderungen

1.1.10 [29.03.2025]

- Modul "Automatische Preisberechnung" - Preisaktualisierung an Shopberechnung angepasst

1.1.9 [25.03.2025]
- Update zu Shopversion 3.1.3
- Theme "blau natur" hinzugefügt
- JS Price Updater geändert
- Barrierefreiheit - Focus-Anker in index.html verändert
- neue Option in der Konfiguration - PayPal Button in Box Warenkorb
- Update Box Cart für PayPal PLUS fuer Shopversion 3.1.2 rev 16207
- SQL-Abfrage für Box Hersteller und Hersteller-Menü aktualisiert
- kleinere Änderungen

1.1.8 [05.02.2025]

- Button BuyNow im Listing geändert
- Box Reviews geändert
- Focus für Screenreader nach Cookie Consent Auswahl gesetzt
- Anzeige Attributgesamtpreis in module/product_options/product_options_v1_select.html
- Attribute Price Updater geändert
- JavaScript Price Updater geändert
- JavaScript-Hinweis Hausnummer bei create_account und create_account_guest
- Templatedateien für PayPal-Express angepasst
- checkout_shipping_block.html - Icon hinzugefügt
- Font-Icons erweitert

1.1.7 [05.11.2024]

- Update zu Shopversion 3.1.2
- Versionsnummer aktualisiert
- bootstrap5a - Schalter soll Menü nach oben scrollen
- FSK18 Hinweis geändert
- Schalter für Anzeige Bannertitel hinzugefügt

1.1.6 [13.10.2024]

- Update zu Shopversion 3.1.1
- Barrierefreiheit bei mehreren Produktbildern verändert
- "X" in Offcanvas stand nicht in rechter Ecke
- Breadcrumb-Divider in CSS-Datei angepasst
- Kundenerinnerung - Anpassung an Modulversion 1.0.4
- If-Abfrage Slidertitel (siehe Forum https://www.modified-shop.org/forum/index.php?topic=43489.msg406306#msg406306)
- Anpassung Templatedateien "product_info..." an Attribute Kombinations Manager
- kleinere Änderungen


1.1.5 [18.07.2024]

- Update zu Shopversion 3.1.0
- Update Bootstrap-Framework zu Version 5.3.3
- Update SCSS-Complier zu Version 1.12.1
- Fix missing span tag (thanks flth)
- Cookie consent - switcher style on focus
- In product_reviews_write review_count is always 0 - behoben



1.1.4 [09.06.2024]

- Kundenerinnerung Mailbetreff angepasst
- Warning in templates/bootstrap5a/source/inc/xtc_show_category.inc.php behoben
- Kontrollkästchen Datenschutz wurde in create_account und create_account_guest stets angezeigt - behoben
- Fehlerhafte Anzeige Button in templates/bootstrap5a/source/inc/xtc_show_category.inc.php behoben
- javascript/extra/cookieconsent.js.php angepasst an OIL.js Consent Management v1.43
- Mailversand Kundenerinnerung nur einmal täglich - Code geändert


1.1.3 [24.04.2024]

- Kundenerinnerung wurde auch ohne Opt-in versandt
- deutsche Selbstlaute in E-Mails

1.1.2 [19.04.2024]

- Modul Kundenerinnerung jetzt mit Opt-in
- Fehler Preload-Pfad für Schrift bei SEF-URLs - behoben
- Reviews werden trotz der Abschaltung in Kundengruppe in Produktinfo angezeigt - behoben
- Nicht definierter Array-Key in admin/bs5_tpl_manager_theme.php - behoben
- Fehler Shop offline behoben
- Durchgestrichene Preise in Info und Listing hinzugefügt
- Kleinunternehmerregelung Footertext - https://trac.modified-shop.org/changeset/15782/

1.1.1 [03.04.2024]

- Weisse Seite nach Update wegen fehlender Konstante - behoben
- css_button.inc.php Konstanten entfernt
- BS5_FILTERBORDERCOLOR_AKTIV war ohne Systemmodul nicht definiert
- Doppelte ID's im HTML - behoben
- Pfade zum Shoplogo auf manchen Systemen fehlerhaft - behoben
- BS5a - Kategoriemenü kann auch auf Produktinfoseite angezeigt werden
- BS5a - statt Kategorieüberschrift wird nur der Kategoriename im Menü angezeigt


1.1.0 [23.03.2024]

- Template "bootstrap5a" mit geänderter Navigation hinzugefügt
- Icon-Fehler bei Passwort anzeigen - behoben
- Link "Einstellungen" wird angezeigt, obwohl nur eine Sprache und ein Land aktiv ist - behoben
- Mailversand in "Kundenerinnerung", "Billiger gesehen" und "Frage zum Artikel" geändert - Fehlermeldung bei IONOS
- Weisse Seite bei Sub-Kategorielisting, wenn Kategoriebild leer, aber Listingbild belegt - behoben


1.0.1 [13.03.2024]

- BS5 Theme - Vorlagen ergänzt (alle Themes sind auf barrierefreie Farbkontraste getestet)
- BS5 Theme-Einstellungen überarbeitet
- BS5 Konfiguration aktualisiert
- bs5.css wird minimiert zu bs5.min.css
- alle Button im Template auf eine Bootstrap-CSS-Klasse umgestellt
- Sterne in Ansicht "Rezension schreiben" wurden nicht angzeigt


1.0.0 [05.03.2024]

- Übertragung der Dateien zu Github

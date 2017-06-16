# UpStore
* Structure Accessible
* Télécharger documents (jpeg/png)
* Rajouter des tags au moment de l'import
  * Tags par défaut (utilisateur / école / classe etc.)
* Rechercher par tags
  * tous les documents d'histoire depuis 7 jours
  * tous les document d'aujourdhui
* Status Original/Upscribing/UpScribed
* Action UpScribe
* Partager avec d'autres utilisateurs
  * Toute une classe
  * Utilisateurs spécifique (amis)
  * Droits d'écriture (partager en lecture ou en écriture)
* Dupliquer un document partagé par quelqu'un d'autre
* Faire un lien entre documents (précédent / suivant)

# UpTrans
* Structure Accessible
* Transformation d'un document utilisant [CamanJS](http://camanjs.com/) ou [cloudinary](http://cloudinary.com/features/image_manipulation) e.g. threshold, deskew, rotate, crop, destripe
* Identifier des zones d'interet (texte/graphique) et définir l'ordre
* Envoyer vers OCR en ligne
  * https://onlineocr.net/
  * http://www.free-ocr.com/ (document layout analysis is not good, i.e. it loses the flow)
  * https://www.microsoft.com/cognitive-services/en-us/computer-vision-api (This preserves document layout, but loses images)
  * https://cloud.google.com/vision/ (not tried yet)
* Sauvegarder resultat de l'OCR pour préparer la phase UpEditor


# UpEditor
* Accessible structure of all interfaces
* WYSIWYG editeur (scope réduit)
  * Hn ne peut contenir que P/UL/OL/Hn+1/IMG
  * Indiquer la structure dans l'éditeur
* Controler la structure avant de sauvegarder
* Intégrer [AsciiMath](http://asciimath.org/) with display handled by [MathJax](https://www.mathjax.org/) javascript library
* intégrer la copy/paste d'une autre source texte (MS Word / Wikipedia) ou d'un image en utilisant OCR

# UpBrowser
* Accessible structure of all interfaces
* Navigation par clavier/manette
  * Par phrase, par H1/H2/H3/H4/H5
    * NVDA [provides examples](http://webaim.org/resources/shortcuts/nvda) of these kind of keyboard shortcuts. Note that NVDA does not recognise phrases as such, but lines (I haven't tested this myself, just going on the shortcuts)
    * Here a [ChromeVox](http://www.chromevox.com/keyboard_shortcuts.html) examples of keyboard shortcuts. Again, sentence level navigation does not seem to exist
    * JAWS, $900 from Freedom Scientific, also allows [navigation by headings](https://www.freedomscientific.com/Training/Surfs-Up/Navigating.htm)
    * Opera Browser has [keyboard navigation built-in](http://www.opera.com/help/tutorials/nomouse/) Note, I haven't been able to get the heading navigation to work
    * Windows 10 Narrator has a [Scan Mode](https://support.microsoft.com/en-us/help/22809/windows-10-narrator-using-scan-mode) which allows the keyboard navigation of a webpage apparently (can't get it to work) but not the TTS of the content.
* TTS
  * De préference avec TTS local sinon Google Translate etc.
* Surlignage de phrase en cours de lecture
* Modifier/sauvegarder profil de consultation (police/couleurs/taille)
* Géneration de TOC automatiquement
* Insérer lien vers précédent/suivant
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
* Transformation d'un document utilisant [CamanJS](http://camanjs.com/) e.g. threshold, deskew, rotate, crop, destripe
* Identifier des zones d'interet (texte/graphique) et définir l'ordre
* Envoyer vers OCR en ligne
  * https://onlineocr.net/
  * http://www.free-ocr.com/ (document layout analysis is not good, i.e. it loses the flow)
  * https://www.microsoft.com/cognitive-services/en-us/computer-vision-api (This presenrves document layout, but loses images)
* Sauvegarder resultat de l'OCR pour préparer la phase UpEditor


# UpEditor
* Accessible structure of all interfaces
* WYSIWYG editeur (scope réduit)
  * Hn ne peut contenir que P/UL/OL/Hn+1/IMG
  * Indiquer la structure dans l'éditeur
* Controler la structure avant de sauvegarder
* Intégrer [AsciiMath](http://asciimath.org/) with display handled by [MathJax](https://www.mathjax.org/) javascript library

# UpBrowser
* Accessible structure of all interfaces
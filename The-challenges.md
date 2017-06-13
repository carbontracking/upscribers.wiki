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

* Accessible structure of all interfaces
* Basic logon/authentication system with google/twitter/facebook logon for users
* Upload Documents with tagging
* Create New document
* Search for documents by tag
* Define basic set of tags for a User, e.g. School/Class
* Each document has "action" buttons for Browse / Edit / Transform 
* Each document has status New/UpScribing/HTML
* Each document has its original form and it's UpScribed form, i.e. html
* Each document can be marked as editable or not
* Edit rights can be assigned manually or my default for a user

# UpTrans
* Transformation d'un document utilisant [CamanJS](http://camanjs.com/) e.g. threshold, deskew, rotate, crop, destripe
* Identifier des zones d'interet (texte/graphique) et définir l'ordre
* Envoyer vers OCR en ligne

* Initial transformation of the document before manual editing
* For text based documents, i.e. word/rtf/txt/odt/pdf-text, generate the html automatically
* For image based documents, i.e. jpeg/png/gif/pdf-image start the OCR operation
* Pre-OCR treatment
  * transform pdf to jpeg
  * include Javascript based image filters that can improve the readability of the scanned document and also improve the OCR accuracy, e.g. threshold, deskew, rotate, crop, destripe
  * The library [CamanJS](http://camanjs.com/) provides many filters with the possiblity of creating more 
  * or use imagemagick
* Accessible structure of all interfaces

# UpEditor
* Accessible structure of all interfaces

# UpBrowser
* Accessible structure of all interfaces
# UpStore
* A CMS that allows users to store/share/upscribe documents 
  * This covers all formats from an input pdf/docx/jpeg to the final html/epub3 file
    * The CMS should also include Javascript based image filters that can improve the readability of the scanned document and also improve the OCR accuracy, e.g. threshold, deskew, rotate, crop, destripe
    * [DocVert](http://static.holloway.co.nz/docvert/) A Python library which converts .DOC files to clean HTML.
      * What it actually does is .DOC to .ODT and then ODT to HTML 
    * The library [CamanJS](http://camanjs.com/) provides many filters with the possiblity of creating more 
  * UpStore is an entry point to [[UpEditor]], i.e. any imported document can be upscribed in [[UpEditor]] and the link between original and upscribed document is maintained.
  * Integrates the sharing and collaborative editing of documents
  * Makes heavy use of tagging of documents for navigation within UpStore e.g. search for all files uploaded today with the tag "French" and "exercise"
  * Must allow merging of documents, i.e. 2 or more documents become 1 document
  * Must allow linking of documents to make multipage "book"

## Handling Books
* When a multipage PDF file or Word document is uploaded, how will we handle the separate pages ??
* We need to keep the "page" concept, with page number, to remain true to the original format
* Each "page" needs to be editable individually
* Browsing needs to integrate the notion of next/previous page and also search by page-number
* How to link multiple html documents together to make a "book" ?

## Specs pour le CodeFest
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

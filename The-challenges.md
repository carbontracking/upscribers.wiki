# UpStore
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
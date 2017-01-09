#UpStore
* A CMS that allows users to store/share/upscribe documents 
  * This covers all formats from an input pdf/docx/jpeg to the final html/epub3 file
    * The CMS should also include Javascript based image filters that can improve the readability of the scanned document and also improve the OCR accuracy, e.g. threshold, deskew, rotate, crop, destripe
    * The library [CamanJS](http://camanjs.com/) provides many filters with the possiblity of creating more 
  * UpStore is an entry point to [[UpEditor]], i.e. any imported document can be upscribed in [[UpEditor]] and the link between original and upscribed document is maintained.
  * Integrates the sharing and collaborative editing of documents
  * Makes heavy use of tagging of documents for navigation within UpStore e.g. search for all files uploaded today with the tag "French" and "exercise"
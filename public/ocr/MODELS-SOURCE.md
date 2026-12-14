# Modèles OCR embarqués

Source officielle : https://github.com/tesseract-ocr/tessdata_fast/tree/4.1.0

Fichiers téléchargés depuis `https://raw.githubusercontent.com/tesseract-ocr/tessdata_fast/4.1.0/` lors de la préparation du projet uniquement. À l’exécution, le navigateur charge les modèles préparés depuis la même origine que le site, sans contacter la source officielle.

- `eng.traineddata` SHA-256 : `7d4322bd2a7749724879683fc3912cb542f19906c83bcc1a52132556427170b2`
- `fra.traineddata` SHA-256 : `ced037562e8c80c13122dece28dd477d399af80911a28791a66a63ac1e3445ca`
- Licence Apache 2.0 : fichier `MODELS-LICENSE` adjacent.

Distribuer ce dossier avec l'application. Le moteur Tesseract est fourni par les dépendances `tesseract.js` et `tesseract.js-core` ; conserver aussi leurs notices et celles des modèles dans `public/THIRD-PARTY.txt`, généré à la construction.

- `nld.traineddata` SHA-256 : `ced0e5e046a84c908a6aa7accbef9a232c4a5d9a8276691b81c6ee64d02963f6` (same official 4.1.0 source; Apache 2.0).

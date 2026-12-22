# Modèles de StellarIA — RomutechAI

Ce dépôt contient les modèles d'images que l'application **StellarIA** (RomutechAI) télécharge à la demande.
Les fichiers se trouvent dans les **Releases**, une par version de modèle (par exemple `robin_image-1.0`).
La release `catalog` contient leur liste, signée par RomutechAI : StellarIA refuse tout autre catalogue
et vérifie chaque fichier (SHA-256) avant de l'utiliser.

Ce sont des modèles publics, renommés dans StellarIA et fournis tels quels, avec l'accord de leur licence :

| Nom dans StellarIA | Modèle d'origine | Auteur | Licence | Modification |
|---|---|---|---|---|
| `robin_image_small` | [FLUX.2 [klein] 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | Black Forest Labs | Apache 2.0 | quantifié en 4 bits ([Runpod](https://huggingface.co/Runpod/FLUX.2-klein-4B-mflux-4bit)) |
| `robin_image` | [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | Z-Image Team (Tongyi-MAI, Alibaba) | Apache 2.0 | quantifié en 8 bits ([mflux-community](https://huggingface.co/mflux-community/z-image-turbo-mflux-q8)) |

RomutechAI n'a pas entraîné ni modifié ces modèles : seul leur nom change.
Texte de la licence Apache 2.0 : [LICENSE-APACHE-2.0.txt](LICENSE-APACHE-2.0.txt).

Contact : https://romutechai.fr

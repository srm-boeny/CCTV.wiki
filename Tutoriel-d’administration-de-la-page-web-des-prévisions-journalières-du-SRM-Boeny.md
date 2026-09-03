# Tutoriel d’administration de la page web des prévisions journalières du SRM Boeny

## Description

Ce tutoriel est destiné à l’administrateur de la page web des prévisions journalières du Service régional de la météorologie Boeny (SRMB).

Les prévisions météorologiques pour la région Boeny sont mises à jour chaque jour. Certains produits, comme les prévisions côtières et maritimes, proviennent directement du site web officiel de Météo Madagascar. D’autres produits, notamment les prévisions du temps pour les chefs-lieux de district, sont élaborés ou améliorés par le SRM Boeny à partir de modèles calibrés et de l’expertise des prévisionnistes.

Les vigilances sont généralement produites à l’échelle nationale. La page web du SRM Boeny doit toutefois afficher uniquement les informations concernant la région Boeny.

Une interface d’administration a été créée afin de simplifier la gestion du contenu. Elle permet à l’administrateur de téléverser des cartes et des images, d’ajouter les descriptions correspondantes et de publier les modifications sans avoir à maîtriser le déploiement d’un site web, Git ou GitHub.

---

## 1. Accéder au site web

Le site est accessible au public à l’adresse suivante : [bit.ly/previBoeny](https://bit.ly/previBoeny).

<div align='center'>
<img width="900" height="500" alt="normal" src="https://github.com/user-attachments/assets/cc24dd98-500c-4016-bdf6-9548da820584" />
</div>

Dans la version 1 du site, les différentes pages défilaient automatiquement : l’utilisateur n’avait pas besoin de cliquer sur l’écran.

Dans la version 2, les pages continuent de changer automatiquement, mais l’utilisateur peut également naviguer manuellement entre elles sans attendre le défilement automatique.

Pour administrer le contenu, l’administrateur doit ouvrir le site dans un navigateur web, puis accéder à la page d’administration en cliquant sur l'icone 'Admin'.

---

## 2. Se connecter à l’interface d’administration

L’administrateur est la personne chargée d’insérer, de modifier et de publier les contenus du site.

Un jeton d’accès (*token*) associé au compte GitHub du SRM Boeny est fourni à l’administrateur. Ce jeton est confidentiel : il ne doit jamais être partagé avec une personne extérieure au SRM Boeny, envoyé par messagerie non sécurisée ou affiché dans une capture d’écran.

<div align='center'>
<img width="900" height="500" alt="login_admin" src="https://github.com/user-attachments/assets/05ba7c34-c11b-4591-9f5e-4b4e17d85499" />
</div>

Pour se connecter :

1. Copier le jeton d’accès dans le champ prévu à cet effet.
2. Cliquer sur **Se connecter**.
3. Attendre l’ouverture de la page d’administration.

<div align='center'>
<img width="900" height="500" alt="admin" src="https://github.com/user-attachments/assets/0f70c463-756d-43da-a642-658659df3e30" />
</div>

> **Important :** en cas de perte, d’exposition ou de partage accidentel du jeton, informer immédiatement le responsable technique afin que celui-ci soit révoqué et remplacé.

---

## 3. Gérer les contenus

Certains contenus sont importés automatiquement depuis le site officiel de Météo Madagascar. Les produits propres à la région Boeny peuvent, quant à eux, être ajoutés ou corrigés par le SRM Boeny.

### 3.1. Prévisions côtières et maritimes

Les prévisions côtières et maritimes appartiennent à la catégorie des prévisions spécialisées, au même titre que les prévisions aéronautiques. Conformément aux recommandations de l’Organisation météorologique mondiale (OMM), ces produits officiels proviennent du service météorologique central.

Les informations concernant la zone de la région Boeny sont extraites automatiquement du site officiel de Météo Madagascar deux fois par jour :

- à 6 h ;
- à 13 h.

<div align='center'>
<img width="900" height="500" alt="cotiere" src="https://github.com/user-attachments/assets/35f37397-5cd3-4a77-8c4a-635911cbf5e6" />
</div>

L’administrateur ne doit pas modifier ces informations officielles.

### 3.2. Prévisions du temps à trois jours

Les prévisions à trois jours pour les chefs-lieux de district de la région Boeny sont produites par le SRM Boeny.

Les cartes peuvent être préparées à l’aide du logiciel d’édition cartographique créé par le SRM Boeny : [https://github.com/srm-boeny/WeatherEditorMap/releases/tag/v1.2].

Cet éditeur permet d’ajouter :

- les pictogrammes représentant le temps prévu ;
- les températures minimales et maximales ;
- la vitesse et la direction du vent.

Les heures de lever et de coucher du soleil sont ajoutées automatiquement par le logiciel. La carte permet ainsi de résumer les prévisions analysées par le prévisionniste tout en intégrant son expertise.

Les prévisions journalières sont normalement intégrées automatiquement au site. L’administrateur peut cependant les corriger ou les remplacer.

<div align='center'>
<img width="900" height="500" alt="previ_content" src="https://github.com/user-attachments/assets/82b94718-2074-4e27-8ca3-a179ec92ca9e" />
</div>

#### Procédure de correction manuelle

1. Dans la section **Contenu des prévisions journalières**, activer l’option **Correction manuelle**.
2. Vérifier les dates affichées :
   - la première section correspond à la date du jour ;
   - la deuxième correspond au lendemain ;
   - la troisième correspond au surlendemain.
3. Insérer la carte correspondant à chacune des dates.
4. Ajouter, si nécessaire, une courte description pour chaque carte.
5. Vérifier la cohérence entre la date, la carte et la description.

La description doit être courte, simple et facile à comprendre. Elle doit distinguer clairement :

- le temps prévu ;
- les températures ;
- le vent.

Si l’administrateur souhaite conserver la description générée automatiquement, il doit laisser vide le champ de description correspondant.

### 3.3. Vigilances et alertes

La publication des vigilances et des alertes n’est pas automatique. L’administrateur doit donc suivre régulièrement les informations diffusées par Météo Madagascar. Lorsqu’une vigilance concerne la région Boeny, il doit l’ajouter dans l’onglet correspondant.

<div align='center'>
<img width="900" height="500" alt="vigi" src="https://github.com/user-attachments/assets/37382e78-ba5c-40ff-abf6-2235e37739f8" />
</div>


#### Choisir le niveau et le type d’aléa

1. Sélectionner dans la liste déroulante le niveau de vigilance, représenté par une couleur : **aucun**, **vert**, **jaune**, **rouge** ou **bleu**.
2. Sélectionner le type d’aléa concerné.

La liste comprend les aléas qui se produisent fréquemment dans la région Boeny, y compris certains phénomènes qui ne font pas nécessairement l’objet d’une vigilance nationale. Le SRM Boeny peut ainsi publier une information spécifique à la région lorsque cela est jugé nécessaire, conformément à la procédure interne de la DGM.

Lorsqu’il existe plusieurs vigilances simultanées, il est recommandé d’afficher en priorité celle dont le niveau est le plus élevé. En cas de phénomène cyclonique, l’alerte cyclonique peut regrouper plusieurs dangers associés, notamment les fortes pluies, les vagues dangereuses et les vents forts.

<div align='center'>
<img width="900" height="500" alt="vigi_updown" src="https://github.com/user-attachments/assets/bc872765-7f63-492e-ad19-94e5a705e4cc" />
</div>

#### Ajouter et organiser une vigilance

1. Dans la section **Contenu des alertes et vigilances**, cliquer sur **Ajouter**.
2. Renseigner les informations demandées.
3. Déplacer la vigilance vers le haut ou vers le bas selon l’ordre d’affichage souhaité.
4. Placer de préférence en haut les vigilances associées au niveau de danger le plus élevé.
5. Activer le champ **Afficher** pour rendre la vigilance visible sur le site.

Si le champ **Afficher** est désactivé, la vigilance reste enregistrée dans l’interface d’administration, mais elle n’apparaît pas sur le site public.

### 3.4. Autres prévisions

Le SRM Boeny peut également publier d’autres prévisions jugées importantes ou propres à la région dans l’onglet **Vigilances et alertes**.

Ces informations apparaîtront sur le site comme une section distincte. Il est donc nécessaire d’ajouter :

- une carte ou une image adaptée ;
- une description courte et précise ;
- la période de validité, lorsque cette information est requise.

---

## 4. Publier les modifications

Une fois toutes les informations vérifiées :

1. Cliquer sur **Publier sur GitHub**.
2. Ne pas fermer la page pendant la publication.
3. Attendre l’affichage du message confirmant que la publication est terminée.

<div align='center'>
<img width="900" height="500" alt="submit" src="https://github.com/user-attachments/assets/6d34be17-7585-44e7-a90c-ea79534a2e86" />
</div>

> **Attention :** éviter de cliquer plusieurs fois sur le bouton de publication pendant le traitement.

---

## 5. Vérifier le résultat et se déconnecter

Après la publication, les modifications sont automatiquement appliquées au site web.

L’administrateur doit ensuite ouvrir ou actualiser le site public et vérifier :

- l’exactitude des dates ;
- la correspondance entre les cartes et les descriptions ;
- l’orthographe et la clarté des textes ;
- l’affichage correct des images ;
- le niveau, la couleur et le type de vigilance ;
- l’ordre d’affichage des contenus ;
- l’absence d’informations périmées.

Si une erreur est constatée, revenir dans l’interface d’administration, effectuer la correction, puis publier de nouveau.

Lorsque toutes les informations sont correctes, cliquer sur **Se déconnecter** et fermer la page d’administration.

---

## 6. Contact

Pour toute question ou suggestion visant à faciliter l’utilisation de l’interface, contacter le SRM Boeny :

- [boenysrm@gmail.com](mailto:boenysrm@gmail.com)
- [andriamihajaranaivoson@yahoo.fr](mailto:andriamihajaranaivoson@yahoo.fr)

---


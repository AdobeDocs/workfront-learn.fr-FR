---
title: Utiliser les expressions ISBLANK et CONTAINS
description: Découvrez comment utiliser et créer les expressions ISBLANK et CONTAINS dans un champ calculé d'Adobe [!DNL Workfront].
feature: Custom Forms
type: Tutorial
role: Admin, Leader, User
level: Experienced
activity: use
team: Technical Marketing
thumbnail: isblank-contains.png
exl-id: 819ffec8-e7e6-4a3c-a589-1348aa09e27d
TQID: 'https://experienceleague.adobe.com/q25cuV-wKAkoEJTzDIho1Ab-XTexGhEZCHReoE0TFxg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 54883ad8c8df3aaee06ba8f8dca64227594c1c77
workflow-type: tm+mt
source-wordcount: '400'
ht-degree: 93%
---
# Utiliser les expressions ISBLANK et CONTAINS

Les expressions CONTAINS et ISBLANK sont toutes deux utilisées pour fournir de simples valeurs vrai ou faux. La différence est que l’expression ISBLANK vérifie si le champ contient une valeur alors que l’expression de texte CONTAINS recherche une chaîne spécifique dans un champ.

Par exemple, pour savoir si un projet possède une description, utilisez l’expression ISBLANK. Si le champ de description est vide, l’expression renvoie la valeur Vrai. Si le champ de description n’est pas vide, elle renvoie la valeur Faux.

![Équilibreur de charge de travail avec rapport d’utilisation](assets/isblank01.png)

Pour rechercher une valeur spécifique dans la description, comme « événement caritatif », utilisez l’expression de texte CONTAINS. Si celle-ci trouve « événement caritatif » dans la description, le champ calculé indique « vrai ». Le champ affiche « faux » si l’expression ne trouve pas « événement caritatif ».

![Équilibreur de charge de travail avec rapport d’utilisation](assets/isblank02.png)

## ISBLANK

L’expression de texte ISBLANK comprend le nom de l’expression et un point de données.

**ISBLANK({data point})**

![Équilibreur de charge de travail avec rapport d’utilisation](assets/isblank03.png)

Dans l’exemple ci-dessus, dans lequel vous souhaitez savoir si le projet comporte une description, l’expression serait :

ISBLANK({description})

## CONTIENT

L’expression de texte CONTAINS inclut le nom de l’expression, le mot ou l’expression que vous recherchez et le champ à rechercher.

**CONTAINS(« expression »,{fields})**

Veillez à placer des guillemets autour du mot ou de l’expression que vous recherchez, sinon l’expression ne sera pas valide.

Dans l’exemple ci-dessus (vous recherchez « événement caritatif » dans la description du projet), l’expression serait :

**CONTAINS(« événement caritatif »,{description})**

![Équilibreur de charge de travail avec rapport d’utilisation](assets/isblank04.png)

**Remarque** : l’expression CONTAINS respecte la casse. Par exemple, si « Événement Caritatif » est mis en majuscules dans le champ de description, mettez cette expression en majuscules dans l’expression.

**CONTAINS(« Événement Caritatif »,{description})**

Les expressions ISBLANK et CONTAINS sont toutes deux utiles pour vérifier la présence d’une valeur. Cependant, il peut s’avérer plus utile de connaître la valeur, de la voir réellement ou d’avoir une sorte de descripteur pour fournir une meilleure information.

Par exemple, si, au lieu de simplement savoir qu’un projet a été converti à partir d’une requête, vous voulez connaître le nom de la requête d’origine.

Dans ce cas, utilisez l’expression CONTAINS conjointement avec une expression IF.

La plupart du temps, les expressions de texte ISBLANK et CONTAINS sont utilisées avec une expression de texte IF.

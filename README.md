# Rats 8.0.4 pour Minecraft 1.18.2

Portage de Rats 8.0.4 (Forge 1.19.4) vers Forge **1.18.2-40.3.0**.

Le code d'origine est celui de la version 8.0.4 publiée pour 1.19.4. Les JSON déjà générés (recettes, loot, modèles, sons) sont conservés. Les générateurs de données 1.19 ne sont pas compilés ; ils sont rangés dans `src/excluded-datagen` pour référence.

## Prérequis

- Java 17
- [Citadel 1.11.3 pour 1.18.2](https://www.curseforge.com/minecraft/mc-mods/citadel/files/3783096) (dépendance obligatoire, téléchargée par Gradle)

## Lancer le client de développement

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ./gradlew runClient
```

Gradle 7.5 est fourni par le wrapper. Il ne démarre pas sur Java 21 : pointe `JAVA_HOME` vers un JDK 17.

Le jar de développement se construit avec :

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ./gradlew build
```

## Ce qui change par rapport à 1.19.4

- Forge `1.18.2-40.3.0`, mappings officiels 1.18.2, Citadel `1.11.3`, JEI `10.2.1.1005` (compilation seulement).
- Les rats utilisent la catégorie de créatures : Forge 1.18.2 ne permet pas d'en créer une nouvelle. Les apparitions sont ajoutées avec `BiomeLoadingEvent`.
- Les motifs de bannière personnalisés n'existent pas comme registre. Les objets de motif appliquent le motif vanilla le plus proche (fleur, cercle, crâne, Mojang).
- Le joueur de flûte ne rejoint pas les raids : la liste des raiders est une énumération fixe.
- Les objets lumineux (gemme, flamme, token, ectoplasme, idole, etc.) utilisent le loader d'objet de Forge 1.18 (`forge:item-layers`). Le loader 1.19 `forge:item_layers` n'existe pas ici et affichait la texture manquante. Les icônes des cases vides de l'inventaire du rat sont ajoutées à l'atlas des blocs, que 1.18 ne remplit pas tout seul.
- Un rat sauvage remarque la nourriture jetée en une demi-seconde, puis marche jusqu'à elle. Le fromage lancé avec la touche pour lâcher compte pour l'apprivoisement : en 1.18 le joueur est le « lanceur » de l'objet, pas son propriétaire de ramassage. De la fumée marque chaque morceau, les cœurs apparaissent quand le rat est apprivoisé (plusieurs fromages, quinze au maximum). Le délai `ratUpdateDelay` ne sert plus qu'aux recherches de coffres et de cultures.
- Le datapack Ratlantis reste optionnel. Le biome `rats:ratlantis` est aussi enregistré dans le code, avec de la pluie : Weeping Angels 1.0.1 plante sinon en cherchant ce biome pendant sa lecture. Son `pack.mcmeta` est au format 9. Les pools et structures (piste du baron, bateau du Dutchrat) sont au format 1.18.2. La piste se pose sur le fond de l'océan, le bateau sur la surface. L'adaptation de terrain 1.19 (`beard_thin`) devient `adapt_noise`. Le bruit du terrain utilise `overworld/sloped_cheese` : la fonction `overworld_amplified/sloped_cheese` n'existe pas en 1.18.2. Le réglage de bruit inclut aussi l'échantillonage, les glissements et le `terrain_shaper` de l'Overworld, que 1.18.2 exige encore.

Licence : GNU LGPL (voir `LICENSE`).

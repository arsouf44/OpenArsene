# ArséMon — L'Aventure Complète

Jeu d'aventure et de capture de créatures **100 % autonome dans un seul fichier HTML** :
ouvrez simplement `arsemon.html` dans un navigateur (aucune installation, aucune connexion requise —
la police pixel est embarquée).

## 🎮 Comment jouer

| Touche | Action |
|---|---|
| `↑ ↓ ← →` ou `ZQSD` | Se déplacer (2D) · avancer/tourner (3D) |
| `ESPACE` / `E` / `Entrée` | Interagir : parler, ramasser, portes |
| `T` | Défier un dresseur adjacent |
| `P` | Arsédex (collection) |
| `I` | Poches : équipe, boîte, objets, **objectifs**, stats |
| `Échap` | Fermer le panneau ouvert |
| `É` ou `*` | Mode éditeur (no-clip, téléportation avec `M`) |
| `0` ×3 | Réinitialiser la sauvegarde |

Sur mobile : croix directionnelle + bouton `A` (interaction) affichés automatiquement.

## 🎯 La Grande Quête d'Arsène

Le jeu a un vrai but, suivi dans **Poches → 🎯 OBJECTIFS** :

1. **8 badges d'arène** — de Sylvara (forêt) au Champion Suprême de la Citadelle ;
2. **Paléontologie** — trouver les 3 espèces fossiles (Raptorios, Cuirassaurus, Aéroptéryx)
   dans les grottes 3D, puis les **réanimer au Laboratoire de Paléogénomique de la
   Citadelle** (dernier niveau) — les spécimens rejoignent l'équipe au **niveau ≈ 25** ;
3. **Météorites** — en ramasser sur la montagne et dans les caves (renouvellement
   **toutes les heures**), les vendre **au gramme** au Musée selon leur rareté réelle
   (une chassignite martienne : 1 % de chance, **4 500 Ⱥ/g**) ;
4. **Capturer Arceus** au Sommet Légendaire et compléter l'Arsédex (40 espèces).

Progression du monde : Village → Forêt → Grotte → Volterre → Allée Électrique →
Lac Cristal → Mont Ardent → Désert de Khéops → Cité de Sable (Musée) → Jungle →
Cité Verte → Royaume du Ciel → Cité des Nuages → Vide Obscur → **Citadelle Finale
(Labo de Paléogénomique)** → Sommet Légendaire. Plus **14 zones secrètes** à découvrir.

## 🕶️ Exploration 3D

Certaines entrées (`🕳️`) basculent en **vue 3D à la 3ᵉ personne** (moteur raycasting
maison, pixelisé mais très détaillé, 60 FPS) :

- **Grotte Cachée** (forêt) · **Caverne de Glace** (lac) · **Sentier des Météores**
  (montagne, en extérieur : ciel, soleil, nuages) — chacune abrite un fossile ;
- **Grotte Luxuriante** (jungle) · **Caverne aux Échos** (désert) ·
  **Failles de l'Abîme** (vide) — caves secrètes à météorites ;
- **Grand Musée** de la Cité de Sable — galerie immersive à **2 étages**
  (fossiles au RDC, les **12 familles réelles de météorites** à l'étage, avec
  visuels 3D réalistes non pixelisés en rotation : figures de Widmanstätten,
  olivine de pallasite, chondres, croûte de fusion…) ;
- **Laboratoire de Paléogénomique** de la Citadelle — séquenceur de réanimation.

## ⚙️ Notes techniques

- Un seul fichier, zéro dépendance réseau, sauvegarde `localStorage`
  (clé `arsemon_v14_save`, migration automatique depuis v9).
- Moteurs procéduraux : sprites 32×32 par archétypes, tuiles de biomes avec
  variation déterministe et couche statique mise en cache, raycaster 384×288,
  rendu physique des météorites (albédo par catégorie réelle).
- Assainissement automatique du monde au démarrage (`sanitizeWorld`) et
  réparation des points d'arrivée (`fixSpawnPoint`).

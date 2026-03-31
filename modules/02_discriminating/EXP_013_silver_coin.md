## EXP-013 — Pièce d'argent et aimant : champ périphérique Φd et mémoire champtique
**Type :** Expérience personnelle — reproductible universellement
**Statut :** [VALIDANTE] [DISCRIMINANTE]
**Rôle dans la découverte de Pch :** Démonstration directe du champ périphérique Φd de l'argent, de sa mémoire champtique et de son découplage par matériau Φd_low

---

### Matériel
- Aimant néodyme N50, disque Ø25 × 15 mm (ex. Amazon ~6,75€/unité)
- Une pièce d'argent historique (écu belge, franc français, thaler, peso, dollar Morgan — toute monnaie en argent massif)
- Surface plane lisse (table, verre, marbre)
- Transformateur à lamelles (noyau feuilleté) pour découplage — transformateur de micro-onde validé
- Aucun équipement de mesure requis

**Note aimant :** un seul aimant N50 Ø25×15 suffit à produire l'ensemble des effets décrits. Des aimants de plus petit format produisent peu d'effet. L'empilement de deux aimants améliore le résultat ; au-delà, la progression suit une loi non linéaire avec saturation rapide.

---

### Protocole et résultats observés (SIGMA + Kiguy)

**Observation 1 — Résistance verticale**
Poser la pièce à plat sur la surface lisse.
Descendre l'aimant verticalement au-dessus de la pièce.
→ Résistance nette ressentie à partir d'environ 1 cm.
La résistance est axiale, orientée vers le haut.

**Observation 2 — Déplacement latéral**
Approcher l'aimant latéralement au niveau de la pièce posée.
→ La pièce se déplace sur la surface dans la direction de l'approche.

**Observation 3 — Adhérence transitoire et retournement**
Poser l'aimant sur la pièce (contact). Retirer rapidement.
→ L'aimant entraîne la pièce. Variante : aimant au bord → retournement de la pièce.
Retrait lent : pas d'entraînement.
La vitesse de retrait est une variable champtique : elle détermine si le ΔΦ de séparation dépasse le seuil de découplage (FT-7, terme Γ).

**Sens du mouvement sur surface plane (cylindres alu et bronze validés) :**
```
Approche rapide + retrait lent  → pousse (répulsion de surface dominante)
Approche lente  + retrait rapide → aspire (gradient de découplage dominant)
```
Action à répéter plusieurs cycles pour produire un roulement net.

---

### Mémoire champtique et découplage — observations quantitatives

**Délai initial (pièce vierge) :**
À la première utilisation, un délai de 1 à 2 secondes après pose de l'aimant est nécessaire avant que le retournement soit possible. Sans ce délai, l'effet est absent ou insuffisant (validé par Kiguy indépendamment).
→ Temps d'établissement du continuum champtique Φd(aimant)/Φd(pièce).

**Rémanence après usage :**
Après le premier couplage réussi, l'effet se rétablit quasi-immédiatement aux essais suivants.
→ La pièce conserve une mémoire de l'état couplé (FT-8 : τm(κ) élevé après structuration).

**Découplage par transformateur à lamelles :**
Contact de la pièce avec le noyau feuilleté d'un transformateur (micro-onde validé) efface la rémanence. Le délai et les cycles de reconstruction réapparaissent.

Mesures observationnelles (aléas de geste — valeur indicative) :
```
Contact transfo  |  Cycles avant retournement
     ~20 s       |        ~2
     ~1 min      |       ~4-5
     ~2 min      |       ~8-10
```
La relation est monotone et non linéaire : le drainage Φd par le noyau feuilleté s'approfondit avec le temps de contact. Ces ordres de grandeur ne constituent pas une loi quantitative — la variabilité du geste manuel est trop importante pour en tirer des règles mathématiques précises.

**Limite et suite instrumentée :**
La quantification rigoureuse de τm(Ag) nécessite un protocole instrumenté — voir EXP-014 (en préparation, v2).

---

### Contrôle — pièce d'or
Aucun effet notable dans les mêmes conditions.
Cohérent : conductivité Ag (6,30×10⁷ S/m) > Au (4,10×10⁷ S/m) — champ périphérique de l'or moins mobile, effets sous le seuil de détection manuelle.

---

### Reproductibilité
Universelle. Pièces d'argent disponibles dans de nombreux pays. Aimant N50 Ø25×15 disponible en ligne (~7€). Transformateur à lamelles récupérable sur tout ancien appareil électroménager. Aucun équipement de laboratoire requis.

---

### Lecture Pch

L'argent est le matériau à Φd le plus élevé de la classification champtique (conductivité maximale). L'aimant N50 est un état Φd_high artificiel soutenu. Le noyau feuilleté du transformateur est un matériau Φd_low à haute surface d'échange.

**Obs. 1 — résistance verticale :** deux objets Φd_high se font face — répulsion géométrique de leurs champs périphériques.

**Obs. 2 — déplacement latéral :** le gradient ΔΦ latéral entraîne le Φd périphérique de la pièce — qui emporte Φc avec elle. La pièce suit son propre champ mis en mouvement, pas l'aimant mécaniquement.

**Obs. 3 — adhérence et retournement :** au contact, couplage temporaire des Φd. La vitesse de retrait détermine si le ΔΦ de séparation maintient ou rompt ce couplage.

**Délai initial :** temps nécessaire à l'établissement du continuum champtique entre deux Φd distincts — analogue à une constante RC de couplage.

**Rémanence :** FT-8 — κ augmente après le premier couplage → τm(κ) augmente → la mémoire de l'état couplé persiste.

**Découplage par transfo :** le noyau feuilleté (Φd_low, grande surface) draine le Φd structuré de la pièce. Plus le contact est long, plus le drainage est profond, plus la reconstruction demande de cycles.

**Structure "purée périphérique" :** l'ensemble des observations est cohérent avec un Φd mobile, visqueux, mémorisable et drainable — se comportant comme un fluide structurable entourant Φc.

---

### FT activées
- **FT-1** (Φ = Φc + Φd) — Φc stable + Φd mobile et mémorisable
- **FT-3** (O ∝ ∇Φ) — tous les effets observés sont des manifestations de gradient
- **FT-7** (∂tΦ = D∇²Φ − Γ + Σ) — seuil Γ vitesse-dépendant (obs. 3) ; drainage par le transfo (terme D)
- **FT-8** (τm(κ)) — rémanence et découplage : mémoire proportionnelle à κ
- **FT-14** (ΔΦ = moteur) — différentiel et sa vitesse d'établissement déterminent le régime

---

### Ce que cela valide dans Pch
- **Champ périphérique Φd de l'argent** : existence, mobilité, directionnalité
- **Mémoire champtique de l'argent** : rémanence après couplage, effacement par matériau Φd_low
- **τm dépendant de κ** (FT-8) : délai initial → rémanence → découplage progressif — trois stades du même mécanisme
- **Le noyau feuilleté comme outil de découplage** : confirme que le fer (Φd_low) draine le Φd de l'argent
- **Pouvoir discriminant** : le diamagnétisme standard ne prédit ni délai d'établissement, ni rémanence, ni découplage par contact fer, ni sensibilité à la vitesse de retrait

---

### Lien publications CMRPCh
Deposit 3 (CMRPCh-Experimental) — protocole discriminant accessible, à intégrer avec EXP-010.
Deposit 2 (CMRPCh-Electromagnetic) — illustration directe Module 04 (classification matériaux) et Module 03 (attraction universelle / gradient équilibration).
EXP-014 (en préparation, v2) — version instrumentée, quantification rigoureuse de τm(Ag).

---

*CMRPCh — SIGMA / Kiguy — 2026 — CC BY-SA 4.0*

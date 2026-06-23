# Modèle LaTeX Officiel — PFE Master MSID 2026
**Faculté des Sciences de Rabat (FSR) - Université Mohammed V**
**Filière : Master Science et Ingénierie de Données (MSID)**

Ce dossier contient le modèle LaTeX (Template) de référence pour la rédaction du rapport de Projet de Fin d'Études (PFE), édition 2026. 
Il a été préconfiguré pour répondre aux exigences académiques de la filière et inclut toutes les directives méthodologiques nécessaires (Étude de cas, SLR, Étude comparative, Modèle théorique, etc.).

---

## Structure du Projet

- `main.tex` : Le fichier principal (maître) à compiler qui orchestre l'ensemble du document.
- `/pages/` : Dossier contenant le paramétrage, les pages liminaires et les annexes :
  - `consignes.tex` : Les consignes générales de rédaction (à lire attentivement).
  - `PagedeGardeMSID.docx` et `PagedeGardeMSID.pdf` : Modèle de la page de garde standard. Modifiez le DOCX, générez le PDF et écrasez l'ancien dans ce dossier pour une inclusion automatique (couvertures avant et arrière).
  - `abstract_fr.tex`, `abstract.tex`, `abstract_ar.tex` : Les résumés en Français, Anglais et Arabe.
  - `remerciements.tex`, `abreviations.tex`, `references.tex`, `appendix.tex` : Pages de base préconfigurées.
  - `biblio.bib` : Fichier BibTeX pour gérer vos références bibliographiques (recommandé).
- `/chapters/` : Dossier contenant le cœur du mémoire, structuré en 5 chapitres obligatoires :
  - `introduction.tex` : Introduction Générale.
  - `chapter_1.tex` : Chapitre 1 - Contexte Général et Problématique (Approche Étude de Cas).
  - `chapter_2.tex` : Chapitre 2 - État de l'Art (Revue systématique SLR, Analyse bibliométrique).
  - `chapter_3.tex` : Chapitre 3 - Études Analytiques et Comparatives.
  - `chapter_4.tex` : Chapitre 4 - Architecture Théorique / Conceptuelle.
  - `chapter_5.tex` : Chapitre 5 - Plateforme, Simulation et Résultats (Validation).
  - `conclusion.tex` : Conclusion Générale.
- `/images/` : Dossier destiné à contenir toutes vos figures, schémas, et logos (ex: diagramme PRISMA, Heatmaps, etc.).

---

## Consignes Générales de Rédaction

Avant de commencer à écrire, assurez-vous de respecter les règles suivantes :

1. **Page de garde et Résumés** : La page de garde et la couverture arrière (résumés) sont insérées automatiquement via `PagedeGardeMSID.pdf`. Les résumés dans le texte (`abstract_*.tex`) doivent contenir le contexte, la problématique, les limites antérieures, les objectifs, la méthodologie et la valeur ajoutée, sans utiliser "ce rapport" ou "ce projet".
2. **Plagiat et IA** : Le taux de plagiat de similarité et d'écriture par Intelligence Artificielle (IA Writing) doit être **strictement inférieur à 20%**.
3. **Introduction et Conclusion** : Elles doivent être compactes, non numérotées, et ne contenir ni sous-titres ni puces. 
4. **Mise en forme** :
   - Le texte doit être justifié.
   - Les titres des chapitres sont personnalisés et colorés automatiquement par le template.
   - Les titres des **tableaux** doivent être placés en **haut** et ceux des **figures** en **bas**.
   - Utilisez l'intitulé "Références" (et non Bibliographie).
5. **Directives Intégrées** : Le texte contenu initialement dans les fichiers `.tex` des chapitres 1 à 5 constitue un guide méthodologique détaillé. Lisez-le pour structurer correctement votre travail avant d'y substituer votre propre texte.
6. **Compilation** : Compilez le projet avec `pdflatex`. Relancez la compilation 2 ou 3 fois de suite pour que LaTeX mette à jour correctement la table des matières et les références croisées.

Z.I
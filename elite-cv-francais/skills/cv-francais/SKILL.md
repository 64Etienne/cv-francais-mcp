---
name: cv-francais
description: "Rédige, relit et fabrique un CV selon les usages français avec les outils du connecteur CV français. À utiliser quand la personne prépare un CV pour la France (stage, alternance, emploi), demande les règles d'un CV français, veut faire relire son CV ou veut un CV d'une page en PDF."
---

# CV français

Le connecteur CV français a trois outils : `conventions_cv_francais` (les règles, avec leurs sources), `verifier_cv` (la relecture d'un texte de CV) et `creer_cv` (un CV d'une page en PDF, gardé 7 jours sur elitetalents.fr). Ce skill décrit l'ordre de travail.

## Les règles d'un CV en France

Appelle `conventions_cv_francais`. Distingue dans la réponse ce qui relève du droit, de l'usage conseillé et du simple conseil, et donne la source de chaque point de droit ou d'usage telle que l'outil la renvoie.

## Relire un CV existant

1. Demande le texte complet du CV s'il n'est pas dans la conversation.
2. Appelle `verifier_cv` avec ce texte.
3. Présente les remarques par niveau (À corriger, À vérifier, Bien), puis propose une version corrigée des passages concernés.

## Créer un CV

1. Rassemble avec la personne : prénom, nom, poste visé, ville, coordonnées professionnelles, disponibilité, expériences (période, poste, entreprise, réalisations), formations, compétences, langues et centres d'intérêt.
2. Utilise seulement ce que la personne a donné. N'invente aucune expérience, aucun diplôme, aucune date ni aucun chiffre : demande ce qui manque.
3. Ne demande ni date de naissance, ni situation de famille, ni numéro de sécurité sociale, ni photo : un CV français n'en a pas besoin.
4. Appelle `creer_cv`, puis donne les deux liens renvoyés (la page et le PDF) et rappelle que le CV est effacé au bout de 7 jours.
5. Si la personne ne veut pas de la ligne de fin qui présente l'évaluation d'Elite, passe `sans_lien_elite: true` à `verifier_cv` et à `creer_cv`.

## En cas d'erreur

- Une réponse d'erreur dit ce qui manque ou ce qui est refusé : corrige la demande et rappelle l'outil.
- « Trop de demandes » : attends une minute avant de rappeler l'outil.
- Si les outils n'apparaissent pas, la personne doit connecter le connecteur CV français depuis la page du plugin (rubrique Connectors).

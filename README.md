# CV français : connecteur MCP pour Claude et ChatGPT

Un connecteur gratuit qui aide un assistant (Claude, ChatGPT, tout client MCP) à **vérifier et fabriquer un CV selon les usages français**. Sans compte, sans installation.

Adresse du connecteur (transport Streamable HTTP) :

```
https://elitetalents.fr/api/mcp/cv
```

Mode d'emploi et règles appliquées : <https://elitetalents.fr/connecteur-cv-francais>

## Ce qu'il fait

| Outil | Rôle |
|---|---|
| `conventions_cv_francais` | Les conventions d'un CV en France, en distinguant le droit (administration, CNIL), les usages conseillés par France Travail et les simples conseils. Chaque règle de droit ou d'usage a sa source. |
| `verifier_cv` | Relit le texte d'un CV : informations de vie privée qu'un recruteur n'a pas à connaître, longueur, coordonnées, preuves chiffrées. Rien n'est enregistré. |
| `creer_cv` | Fabrique un CV d'une page, en PDF à texte réel (lisible par les logiciels de tri des recruteurs), à partir des informations données par la personne. |

## L'ajouter

- **Claude** : réglages, puis « Connecteurs », ajouter un connecteur personnalisé et coller l'adresse.
- **ChatGPT** : chatgpt.com/plugins, « + », puis « Add custom MCP server », et coller l'adresse.
- **Claude Code** : `claude mcp add --transport http cv-francais https://elitetalents.fr/api/mcp/cv`

Exemples de demandes : « Relis mon CV selon les usages français », « Fais-moi un CV d'une page pour une alternance en comptabilité ».

## Les règles et leurs sources

- Aucun texte ne fixe le contenu d'un CV ; la photo est facultative ; le candidat doit être de bonne foi : [Service-Public.fr, « Curriculum vitae (CV) »](https://www.service-public.fr/particuliers/vosdroits/F33336).
- Un recruteur ne peut demander que des informations en lien direct avec le poste ; le numéro de sécurité sociale, la situation de famille, l'état de santé ou la nationalité d'origine n'ont pas à lui être donnés : [CNIL, « Recrutement : quelles informations peut-on me demander ? »](https://www.cnil.fr/fr/cnil-direct/question/recrutement-quelles-informations-peut-me-demander).
- Une page, une page et demie au plus ; trois centres d'intérêt plutôt qu'une dizaine : conseils de [France Travail](https://www.francetravail.fr/candidat/vos-recherches/preparer-votre-candidature/cv-lettre-de-motivation-e-mail/comment-faire-son-cv-quand-on-a.html).

Sources relues le 4 décembre 2026.

## Vos données

La relecture ne garde rien. Quand un CV est créé, son contenu est gardé 7 jours au plus sur elitetalents.fr, à une adresse impossible à deviner, le temps de télécharger le PDF ; il est ensuite effacé. Le connecteur ne demande ni date de naissance, ni situation de famille, ni numéro de sécurité sociale. Politique de confidentialité : <https://elitetalents.fr/legal/confidentialite>.

## Qui le publie

[Elite](https://elitetalents.fr) permet à un stagiaire ou à un alternant de faire évaluer son travail par son tuteur ou son manager, et d'obtenir une page vérifiée à joindre à son CV. Ce connecteur est un outil gratuit d'Elite. Contact : etienne@elitetalents.fr.

---

**English summary.** A free remote MCP server that helps assistants review and build a CV following French conventions: sourced rules (French administration, CNIL, France Travail), a privacy-aware review, and a one-page PDF with real text. No account needed. Endpoint: `https://elitetalents.fr/api/mcp/cv`.

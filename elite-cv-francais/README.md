# CV français (Elite)

Write a CV that follows French hiring conventions with Claude. The plugin bundles the CV français connector (a remote MCP server run by Elite Talents) and a skill that tells Claude in which order to use it. Content is in French. No account, no sign-in.

## What it does

- **Conventions**: what a French CV is expected to contain, point by point, separating the law (French administration, CNIL), the practices recommended by France Travail and plain advice, each with its source.
- **Check**: reads the text of a CV and flags private information a recruiter has no right to ask for (date of birth, family situation, social security number), length, missing contact details and achievements without evidence. Nothing is stored.
- **Create**: builds a one-page PDF CV with real, selectable text from the details the person gives, and returns a page where the PDF can be downloaded.

## Use it

After adding the plugin, connect CV français under Connectors on the plugin's page, then ask for example:

- « Quelles sont les règles d'un CV en France ? Je postule à un stage à Lyon. »
- « Relis mon CV selon les usages français : » followed by the CV text.
- « Fais-moi un CV d'une page pour une alternance en comptabilité : » followed by your experience and education.

## Promotion in results

The results of the check and create tools end with one line from Elite Talents, the publisher, presenting its own service: an internship or work-study evaluation filled in by the tutor, free for the student, with a link to https://elitetalents.fr/demande-evaluation. The download page of a created CV on elitetalents.fr shows the same offer. There are no affiliate links and no third-party ads, and the PDF itself carries none. To leave the line out, ask Claude to drop it: the tools then get `sans_lien_elite: true`.

## Data

The plugin runs nothing on your computer. The connector at https://elitetalents.fr/api/mcp/cv receives only what Claude sends for the tool called: the CV text to check, or the details of the CV to create. A created CV is kept 7 days at most on elitetalents.fr, at an address that cannot be guessed, with a keyed hash of the requester's network address used only for rate limiting, then deleted. Nothing is shared with third parties or reused. The connector never reads conversations, memory or files.

- Documentation: https://elitetalents.fr/connecteur-cv-francais
- Privacy policy: https://elitetalents.fr/legal/confidentialite
- Support: https://elitetalents.fr/contact

## License

MIT

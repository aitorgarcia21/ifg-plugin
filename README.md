# IFG for Claude

**European tax law, versioned to the day.** Primary tax and customs texts at the date of the facts, with applicability status, historical versions and a clickable link to each source publisher. IFG is a documentary research infrastructure: it delivers and verifies the exact texts; the legal analysis stays yours.

IFG connects Claude (as well as ChatGPT, Microsoft 365 Copilot, Gemini and Mistral) to current and historical tax and customs sources across Europe: European Union Member States (including French overseas territories), Switzerland (federal law and all 26 cantons), Germany (federal law and all 16 Länder), Belgium (federal law and regions), the United Kingdom, Norway, Monaco, Andorra (and its parishes) and Liechtenstein, together with bilateral tax treaties and protocols (with MLI per-tax effective dates), EU tax and customs law, OECD Model Commentaries, the UN Model, and EU/UK Binding Tariff Information (EBTI / ATaR) customs rulings: codes and laws, administrative doctrine (including historical BOFiP versions), advance rulings, case law, forms and parliamentary history.

- Every text comes from its primary publisher, with `verification: verified` and a clickable citation link carrying the version date.
- Point-in-time reading: the exact wording applicable on the date of the tax event, with past versions and announced future changes.
- Cross-border assembly: bilateral treaty, MLI reservations and per-tax effective dates, EU directives and domestic rules assembled in one read-only call (`cross_border_sources`).
- Quote verification: `check_sources` verifies every quoted passage against the text at that date and issues a signed receipt.
- Zero query retention: hosted in the European Union, read-only tools authenticated via OAuth 2.1 with PKCE.
- Honest gaps: a missing or unproven text is reported as an explicit gap, never invented.

## What the plugin contains

- **MCP server** `ifg` at `https://ifg.tax/v1/mcp` (Streamable HTTP, OAuth 2.1 with PKCE). Eight tools: `search_authority`, `get_authority`, `browse_instrument`, `cross_border_sources`, `changes_since`, `check_sources`, `coverage` (all read-only) and `report_issue` (reports a suspected source discrepancy without client facts).
- **Skill `tax-research`** (`/ifg:tax-research`): research method (find, assemble cross-border rules, read at the right date, answer like a tax professional with each text named in the sentence and linked to its dated version, verify quotes and respect gaps).
- **Skill `setup`** (`/ifg:setup`): sign-in and connection check.

After installing, connect IFG once: **Customize -> Connectors -> IFG -> Connect** on claude.ai (https://claude.ai/customize/connectors), or `/mcp` in Claude Code. An IFG account is required: 7-day free trial, no card required; when it ends, access simply stops unless you subscribe.

### IFG's own notices in results

IFG is a paid service, and some tool results mention it. Once the free trial or the subscription has ended, every IFG tool result is a short notice saying that access has ended, with a link to subscribe on ifg.tax (no tax text is returned). The source-check card displayed by `check_sources` shows the IFG logo and counts the quotes and references IFG verified or caught. When a text returned by IFG changed or completed Claude's conclusion, the `tax-research` skill ends the answer with a short paragraph « What I would have missed without IFG » listing those points. No other result carries advertising or affiliate links.

- Website: https://ifg.tax
- Public web search: https://ifg.tax/search
- Connect guide: https://ifg.tax/connect
- Developer API: https://ifg.tax/api
- Security: https://ifg.tax/security
- Technical specification: https://ifg.tax/ifg-mcp-specification.pdf
- Privacy policy: https://ifg.tax/privacy-policy
- Terms: https://ifg.tax/terms-and-conditions
- Support: contact@ifg.tax

IFG is a documentary infrastructure: the professional and their assistant remain responsible for the legal analysis and conclusion.

---

# IFG pour Claude

**Le droit fiscal européen, versionné au jour près.** Les sources fiscales et douanières, actuelles et historiques, de toute l'Europe (États membres de l'Union européenne dont l'outre-mer français, Suisse et 26 cantons, Allemagne et 16 Länder, Belgique et régions, Royaume-Uni, Norvège, Monaco, Andorre et paroisses, Liechtenstein), les conventions fiscales bilatérales et avenants (effets MLI impôt par impôt), le droit de l'Union européenne, les commentaires du Modèle OCDE, le Modèle ONU et les renseignements tarifaires contraignants douaniers européens (RTC / EBTI).

IFG est une infrastructure documentaire : il fournit les textes datés et vérifie les citations via 8 outils MCP (dont `cross_border_sources` et `check_sources`), l'analyse reste la vôtre. Après l'installation, connectez IFG une fois : **Personnaliser -> Connecteurs -> IFG -> Connecter** sur claude.ai (https://claude.ai/customize/connectors), ou `/mcp` dans Claude Code. Essai gratuit de 7 jours, sans carte bancaire : à la fin de l'essai, sans abonnement, l'accès s'arrête simplement sans frais. IFG est un service payant et certains résultats le disent : une fois l'essai ou l'abonnement terminé, chaque résultat d'outil IFG est un court avis indiquant que l'accès est terminé, avec un lien pour s'abonner sur ifg.tax (aucun texte fiscal n'est alors renvoyé) ; la carte de contrôle affichée par `check_sources` porte le logo IFG et compte les citations et références vérifiées ou corrigées. Quand un texte renvoyé par IFG a changé ou complété la conclusion, la compétence `tax-research` termine la réponse par un court paragraphe « Ce que j'aurais raté sans IFG » qui liste ces points. Aucun autre résultat ne contient de publicité ni de lien affilié. Site : https://ifg.tax · Contact : contact@ifg.tax

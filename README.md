# Mon journal de veille
[google](https://www.google.com)
[yahoo](https://www.yahoo.com)
[mdn](https://www.mdn.com)

## 30/10/2026 — Les mots de passe

**Source** : Recommandations pour maîtriser sa sécurité (https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite) — CNIL

**Ce que j'ai appris** : deux ou trois phrases, avec vos mots.
    -Bien qu'étant la solution d'authentification la plus répandue, les mots de passe sont une sécurité faible bien qu'acceptable
    -Un bon mot de passe à beaucoup d'entropie (hazard)

**Pourquoi c'est utile pour un développeur web** : Pour assurer l'intégrité et la confidentialité des informations utilisées sur les pages que l'on crée

**Ce que je vais faire ou vérifier** : Faire un tour de vérification de mes mots de passe sur différents sites et services pour renforcer les plus faibles

## 13/11/2026 — Baseline

- **Source** : [Baseline - Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Baseline) — MDN
- **Ce que j'ai appris** : Baseline résume quelles fonctionalités sont disponibles sur quels navigateurs et plateformes et ne remplace pas les tests de ces fonctions
- **Pourquoi c'est utile pour un développeur web** : Permet de savoir ce qu'il vaut mieux utiliser
- **Ce que je vais faire ou vérifier** : Vérifier si des fonctionalités que je souhaite utiliser sont limitées ou dépréciées

## 20/11/2026 — Les nouveautés de JavaScript

- **Source** : [Ecma TC39](https://tc39.es/) —  Ecma International
- **Ce que j'ai appris** : TC39 est un groupe de développeurs et implémenteurs JavaScript travaillant en collaboration avec la communauté à la maintenance et l'évolution de JS.
- **Pourquoi c'est utile pour un développeur web** : Il est nécessaire de suivre l'évolution de JS qui est extrêmement important au développement web et de rester informer de ses nouvelles failles et fonctionalités.
- **Ce que je vais faire ou vérifier** : Je vais me renseigner sur d'autres groupes pouvant avoir cette même fonction vis-à-vis d'autres langages.

## 30/11/2026 — Injection A05

- **Source** : [OWASP Top 10](https://top10.owasp.org/2025/A05_2025-Injection/) — OWASP
- **Ce que j'ai appris** : Une injection est l'exploitation d'une vulnérabilité dans une page/application permettant à l'utilisateur d'éxécuter du code à l'intérieur.
- **Pourquoi c'est utile pour un développeur web** : 100% des applications sont testées par rapport à au moins une méthode d'injection.
- **Ce que je vais faire ou vérifier** : Me renseigner sur comment repérer ces failles pour ne pas m'y exposer.

## 04/12/2026 — Les données stockées dans le navigateur

- **Source** : [HTML5 Security - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWSAP 
- **Ce que j'ai appris** : Il vaut mieux utiliser localStorage quand l'accès au données ne demande pas d'autorisation ou autentification particulière. Des attaques XSS peuvent récupérer les données stockées dedans ainsi que charcher des données malicieuses.
- **Pourquoi c'est utile pour un développeur web** : Pour ne pas risquer de s'exposer à des failles en traitant des données importantes de manière peu sécurisée
- **Ce que je vais faire ou vérifier** : Me renseigner sur les cas dans lesquels il est raisonnable d'utiliser localStorage.



## 11/12/2026 — Une page en HTTPS qui appelle une API 

- **Source** : [Multiples Vulnérabilités dans Google Chrome](https://cert.cyber.gouv.fr/avis/CERTFR-2026-AVI-1653/) — CERT-FR 
- **Ce que j'ai appris** : Le 2 décembre 2026, plusieurs vulnérabilités ont été découvertes dans les versions Extended Stable de Google Chrome antérieures à 156.0.8078.129 sous Windows et Mac. Les risques n'ont pas été spécifiés par l'éditeur qui à sorti des correctifs pour remédier à ces problèmes.
- **Pourquoi c'est utile pour un développeur web** : Les failles d'un navigateur se répercutent directementsur les mesures que l'on doit prendre pour nos sites.
- **Ce que je vais faire ou vérifier** : Suivre les actualités des principaux navigateurs.

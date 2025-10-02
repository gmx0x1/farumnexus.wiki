**Posté par :** `sysadmin_iDeean` — 2025-07-12 09:11

> Salut l’équipe — j’ai poussé récemment acme/gateway:1.0.2 sur la registry interne.
> 
> 
> Petite info opérationnelle : l’image embarque encore une vieille version de `jsonwebtoken` — on n’a pas eu le temps de faire la migration. Si quelqu’un peut s’en occuper cette semaine, c’est top. ✅
> 
> J’ai gardé une route `/user-service` utile pour les tests internes (elle permet de lancer des commandes en admin sur des serveurs). En prod ce sera restreint, mais sur staging c’est pratique pour debug.
> 

---

**Réponse par :** `dev_Robjr` — 2025-07-12 10:03

> Merci Jules — peux-tu ouvrir un ticket pour la mise à jour de jsonwebtoken 🥲 ? J’ai vu des warnings upstream sur le traitement des algos. On devrait vérifier la config verify() dès que possible.
> 

---

**Réponse par :** `ops_gmx0x1` — 2025-07-12 10:45

> Petite note opérationnelle : en staging je laisse parfois le conteneur en mode debug (logs et headers complets) pour les intégrations. Prudence si vous laissez ça accessible — des tokens peuvent apparaître dans les logs. 🤡
> 

---

**Nouveau message par :** `sysadmin_Ideaan` — 2025-07-14 08:21

> Sur staging j’ai repéré un comportement bizarre avec le wrapper JWT : il accepte dans certains cas des tokens construits différemment — je n’ai pas encore creusé mais je l’ai noté.
> 
> 
> Le point d’auth est `/login` et la page de reverses proxy des services internes est `/user-service`. Je crée un ticket pour durcir `jwt.verify()`.
> 

---

**Question par :** `community_user` — 2025-07-14 09:00

> Est-ce que quelqu’un confirme si on voit des tokens en clair dans les sorties de debug ? Je prépare un script pour nettoyer les traces dans les logs.
> 

---

**Réponse de `sysadmin_Ideaan` — 2025-07-14 09:12**

> Oui, en staging on capture headers, il faut verifier le tokens avec l'outils de développement des navigateur avec la touche f12. — donc potentiellement, oui. On va corriger ça prochainement.
> 

---

**Indice réseau (par appliance support) :** `ops_gmx0x1` — 2025-07-14 11:07

> Pour ceux qui testent localement : sur notre VM de labo j’ai accédé à l’UI de la page login via http://192.168.1.82, port exposé 80. En ajoutant /login, cependant il faut bien avoir les accès login qui sont géré via la signature token.
> 
> 
> (C’est du staging, pas déployé en prod.)
> 

---

**Réponse par :** `dev_maria` — 2025-07-14 11:30

> Bon point Luc — ce genre d’info dans des logs rend l’OSINT très simple. On ajoutera une note pour masquer IP/ports dans les captures.😂
> 

---

**Rappel rapide (`post par un modérateur`)**

> Nous utilisons un réseau interne fermé pour les services critique. n’oubliez pas de passer par l’API-gateway qui nous sert de reverse proxy. 😅
>
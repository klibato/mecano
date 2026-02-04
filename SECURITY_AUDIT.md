# Rapport d'Audit de Securite - dusa_mechanic (FiveM Script)

**Date:** 2026-02-04
**Script:** dusa_mechanic v1.0 (Dusa Mechanic Script)
**Auteur declare:** dusadev.tebex.io
**Plateforme:** FiveM (GTA V Multiplayer)
**Fichiers analyses:** 27 fichiers de code (13 Lua, 2 JS, 1 HTML, 1 SQL, 7 CSS)

---

## VERDICT FINAL: SAFE (avec reserves) &#x2705;

**Aucun code malveillant detecte.** Le script est un module FiveM mecanique/tuning legitime. Il ne contient ni backdoor, ni reverse shell, ni exfiltration de donnees, ni keylogger. Cependant, plusieurs **vulnerabilites de securite applicative** (propres au contexte FiveM) ont ete identifiees.

---

## 1. Detection de Code Malveillant

### 1.1 Backdoors / Reverse Shells
| Critere | Resultat |
|---------|----------|
| Reverse shell | **Non detecte** |
| Connexions sortantes suspectes | **Non detecte** |
| PerformHttpRequest vers serveurs externes | **Non detecte** |
| Spawn de processus systeme | **Non detecte** |

### 1.2 Exfiltration de Donnees
| Critere | Resultat |
|---------|----------|
| Vol de tokens/credentials | **Non detecte** |
| Acces fichiers sensibles (~/.ssh, ~/.config) | **Non detecte** |
| Envoi de donnees vers webhooks Discord/Telegram | **Non detecte** |
| Keylogger / capture d'entrees | **Non detecte** |

### 1.3 Modifications Systeme Non Autorisees
| Critere | Resultat |
|---------|----------|
| Modification de variables d'environnement | **Non detecte** |
| Elevation de privileges | **Non detecte** |
| Acces au systeme de fichiers hote | **Non detecte** |
| Execution de commandes OS (os.execute, io.popen) | **Non detecte** |

### 1.4 Code Obfusque
| Critere | Resultat |
|---------|----------|
| Base64 encode/decode | **Non detecte** |
| eval() / exec() suspects | **Non detecte** |
| loadstring() / dofile() | **Non detecte** |
| Imports dynamiques caches | **Non detecte** |
| Strings chiffrees | **Non detecte** |

### 1.5 Fichier .fxap
Le fichier `.fxap` contient des donnees binaires (systeme d'escrow/DRM Tebex/cfx.re). C'est un mecanisme standard de protection de scripts commerciaux FiveM. **Non suspect** dans ce contexte, mais son contenu ne peut pas etre audite car il est chiffre.

---

## 2. Analyse des Communications Reseau

### 2.1 URLs Hardcodees
Toutes les URLs trouvees sont **legitimes et attendues** :

| Fichier | URL | Analyse |
|---------|-----|---------|
| `config.lua` | `https://discord.gg/gaJJjnKGpg`, `https://discord.gg/TCD9zn8Xqx` | Liens Discord du developpeur (en commentaires) |
| `config.lua` | `https://media.discordapp.net/attachments/...` | Images d'items pour le crafting (CDN Discord public) |
| `config.lua` | `https://static.vecteezy.com/...` | Image d'item (CDN public) |
| `config.lua` | `https://lesimov.gitbook.io/dusa-docs` | Documentation (en commentaire) |
| `index.html` | `https://cdn.jsdelivr.net/...`, `https://cdnjs.cloudflare.com/...`, `https://fonts.cdnfonts.com/...` | CDN publics pour librairies JS/CSS (Vue, GSAP, Coloris, ProgressBar.js, iro.js) |
| `main.js` | `https://dusa_mechanic/...` | **NUI callbacks internes FiveM** - ce sont des appels locaux au serveur de jeu, PAS des requetes Internet |
| `client.lua` | `https://picsum.photos/300/300`, `https://encrypted-tbn0.gstatic.com/...` | Images placeholder pour avatars |

### 2.2 Requetes HTTP Externes
- **Aucune** requete `PerformHttpRequest` (API Lua FiveM pour HTTP) detectee
- **Aucun** `fetch()` vers des serveurs externes (tous les `fetch()` ciblent `https://dusa_mechanic/` qui est le protocole NUI interne)
- **Aucun** `XMLHttpRequest` vers des serveurs externes (meme constat)
- **Aucun** telechargement de payloads additionnels

---

## 3. Vulnerabilites de Securite Applicative (contexte FiveM)

### &#x26A0;&#xFE0F; NIVEAU MOYEN - Absence de Validation Server-Side sur Certains Events

**Probleme:** Plusieurs `RegisterServerEvent` ne verifient pas si le joueur a les permissions necessaires avant d'executer des actions sensibles. Un joueur malveillant avec un mod menu pourrait trigger ces events directement.

| Ligne | Fichier | Event | Risque |
|-------|---------|-------|--------|
| 254 | `server/server.lua` | `dusa_mechanic:sv:removeMoney` | Pas de verification que le joueur est mecanicien. Un joueur pourrait retirer de l'argent de la caisse. |
| 319 | `server/server.lua` | `dusa_mechanic:sv:updateRank` | Pas de verification de permission. Un employe pourrait modifier les rangs. |
| 553 | `server/server.lua` | `dusa_mechanic:sv:vault` | Verification partielle : verifie l'argent mais pas si le joueur a le droit de deposer/retirer. |
| 591 | `server/server.lua` | `dusa_mechanic:sv:setFee` | Pas de verification du rang du joueur. |
| 609 | `server/server.lua` | `dusa_mechanic:sv:setDiscount` | Pas de verification du rang du joueur. |
| 627 | `server/server.lua` | `dusa_mechanic:sv:setName` | Pas de verification du rang du joueur. |
| 645 | `server/server.lua` | `dusa_mechanic:sv:kickStaff` | Pas de verification du rang du joueur. |
| 791 | `server/server.lua` | `dusa_mechanic:sv:craftItem` | Un joueur pourrait craft sans avoir les materiaux. |
| 739 | `server/server.lua` | `dusa_mechanic:sv:addElement` | Pas de verification de propriete du vehicule. |
| 741 | `server/server.lua` | `dusa_mechanic:sv:saveModification` | Pas de verification de propriete du vehicule. |
| 819 | `server/server.lua` | `dusa_carlift:server:deleteEntity` | N'importe quel joueur peut supprimer n'importe quelle entite. |

**Impact:** Exploitation dans le contexte du jeu uniquement (triche en jeu). Pas d'impact sur le systeme hote.

### &#x26A0;&#xFE0F; NIVEAU FAIBLE - CDN Externes sans Integrite (SRI)

**Fichier:** `web/index.html` (lignes 24-32)

Les scripts JavaScript charges depuis des CDN (`cdn.jsdelivr.net`, `cdnjs.cloudflare.com`) n'utilisent pas d'attributs `integrity` (Subresource Integrity). En theorie, si ces CDN etaient compromis, du code malveillant pourrait etre injecte. Dans le contexte NUI de FiveM, l'impact est limite a l'interface du joueur.

### &#x26A0;&#xFE0F; NIVEAU FAIBLE - Variable Globale Non-Scope

**Fichier:** `server/server.lua` (ligne 286)
```lua
id = 'ASDASD'  -- variable globale non-locale dans un event handler
```
Ce n'est pas une vulnerabilite de securite mais un bug residuel de debogage.

### &#x26A0;&#xFE0F; NIVEAU INFO - SQL utilise des Requetes Parametrees

Point positif : toutes les requetes SQL utilisent des **parametres** (`@param`), ce qui previent les injections SQL. Exemple :
```lua
MySQL.Async.execute('UPDATE dusa_mechanic SET mechanic = @mechanic WHERE m_id = @m_id', {
    ['@mechanic'] = json.encode(mechanicTable),
    ['@m_id'] = id,
})
```

---

## 4. Inventaire des Fichiers Critiques

| Fichier | Taille | Role | Verdict |
|---------|--------|------|---------|
| `server/server.lua` | 929 lignes | Logique serveur principale | &#x2705; Clean |
| `client/client.lua` | ~2500 lignes | Logique client principale | &#x2705; Clean |
| `client/carlift.lua` | 485 lignes | Gestion des ponts elevateurs | &#x2705; Clean |
| `client/tow.lua` | 151 lignes | Systeme de remorquage | &#x2705; Clean |
| `client/craft.lua` | 288 lignes | Systeme de crafting | &#x2705; Clean |
| `client/zones.lua` | 149 lignes | Zones d'interaction | &#x2705; Clean |
| `client/functions.lua` | 27 lignes | Fonctions utilitaires (blips) | &#x2705; Clean |
| `bridge/esx/server.lua` | 95 lignes | Bridge ESX serveur | &#x2705; Clean |
| `bridge/esx/client.lua` | 115 lignes | Bridge ESX client | &#x2705; Clean |
| `bridge/qb/server.lua` | 106 lignes | Bridge QB-Core serveur | &#x2705; Clean |
| `bridge/qb/client.lua` | 127 lignes | Bridge QB-Core client | &#x2705; Clean |
| `config.lua` | 1756 lignes | Configuration + traductions | &#x2705; Clean |
| `fxmanifest.lua` | 82 lignes | Manifeste FiveM | &#x2705; Clean |
| `web/js/main.js` | ~2453 lignes | Frontend Vue.js | &#x2705; Clean |
| `web/js/vue.min.js` | Minifie | Vue.js 2.7.14 (framework) | &#x2705; Clean (librairie standard) |
| `web/index.html` | ~1400 lignes | Interface HTML | &#x2705; Clean |
| `_installation/esx/items.sql` | 18 lignes | Script SQL d'installation | &#x2705; Clean |
| `.fxap` | Binaire | DRM/Escrow Tebex | &#x2753; Non auditable (chiffre) |

---

## 5. Recommandations Avant Execution

1. **Securite OK pour execution** - Le script ne presente aucun comportement malveillant. Il peut etre installe sur un serveur FiveM.

2. **Corriger les validations server-side** - Les events serveur devraient verifier que le joueur declencheur a les permissions adequates (est mecanicien, a le bon rang, etc.) pour prevenir l'exploitation par des joueurs avec des mod menus.

3. **Ajouter SRI aux CDN** - Pour `index.html`, ajouter des attributs `integrity` aux balises `<script>` et `<link>` chargeant depuis des CDN externes.

4. **Nettoyer le code de debogage** - Ligne 286 de `server.lua` contient `id = 'ASDASD'` qui est un artefact de debogage.

5. **Le fichier .fxap n'est pas auditable** - C'est un fichier d'escrow Tebex standard. Si le script provient d'une source non officielle (leak/pirate), ce fichier pourrait potentiellement contenir du code non verifiable. Privilegier l'achat via Tebex officiel.

---

## 6. Resume

| Categorie | Statut |
|-----------|--------|
| Backdoors / Reverse shells | &#x2705; Aucune |
| Exfiltration de donnees | &#x2705; Aucune |
| Keylogger / capture | &#x2705; Aucun |
| Communications reseau suspectes | &#x2705; Aucune |
| Webhooks Discord/Telegram | &#x2705; Aucun (seulement liens en commentaires) |
| Code obfusque | &#x2705; Aucun |
| Telechargement de payloads | &#x2705; Aucun |
| Acces fichiers sensibles | &#x2705; Aucun |
| Elevation de privileges | &#x2705; Aucune |
| Requetes SQL parametrees | &#x2705; Oui (protection contre injection SQL) |
| Validation server-side | &#x26A0;&#xFE0F; Insuffisante (exploitation en jeu possible) |
| Integrite CDN (SRI) | &#x26A0;&#xFE0F; Absente |

**Conclusion:** Script FiveM mecanique/tuning **legitime et sans danger** pour le systeme hote. Les seules preoccupations sont des vulnerabilites de securite applicative classiques dans l'ecosysteme FiveM (manque de validation cote serveur) qui pourraient permettre de la triche en jeu mais ne representent aucun risque pour le serveur ou les donnees.

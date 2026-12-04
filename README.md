# Le Petit Monde 🌍 – page de vente

Site statique (une seule page) : vente de la méthode à 5 €, paiement PayPal, écran « Merci pour votre paiement » affiché uniquement quand PayPal confirme l'encaissement.

## Avant la mise en ligne : 3 choses à remplir dans `index.html`

En bas du fichier, dans `CONFIG` :
1. `paypalClientId` : ton **Client ID PayPal "Live"** (voir plus bas). Tant qu'il vaut `A_REMPLACER`, la page affiche « Le paiement n'est pas encore activé ».
2. `discordInvite` : le lien d'invitation de ton serveur Discord (`https://discord.gg/...`, à créer sans date d'expiration).

Dans le pied de page :
3. **Mentions légales** : remplace `[À COMPLÉTER …]` par ton nom ou nom commercial (et ton n° SIRET si tu es micro-entrepreneur). C'est obligatoire pour vendre en France.

## Obtenir le Client ID PayPal
1. Il faut un compte **PayPal Business** (gratuit, on peut convertir un compte perso).
2. Va sur **developer.paypal.com** → connecte-toi → **Apps & Credentials** → onglet **Live** → **Create App**.
3. Copie le **Client ID** (la longue suite de lettres). ⚠️ Ne copie jamais le **Secret**, il ne doit aller nulle part.

## Mettre en ligne sur GitHub Pages (sans rien installer)
1. Crée un compte sur **github.com**.
2. **New repository** → nom : `lepetitmonde` → **Public** → Create.
3. **Add file → Upload files** → glisse **tout le contenu** de ce dossier (`index.html`, `README.md` et le dossier `img`) → **Commit changes**.
4. **Settings → Pages** → Source : *Deploy from a branch* → branche `main`, dossier `/ (root)` → **Save**.
5. Après 1 à 2 minutes, ton site est en ligne : `https://TONPSEUDO.github.io/lepetitmonde/`.
6. Mets ce lien dans tes bios, sous « Tu veux apprendre à faire des vidéos comme moi ? 👇👇 ».

## Ce qui n'est PAS sur ce site (et ne doit jamais y être)
Les prompts : ils sont dans le salon privé du Discord. Tout ce qui est sur GitHub Pages est public.

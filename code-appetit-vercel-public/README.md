# Code Appétit — pack statique (anti-404 Vercel)

## Structure
```
public/
  index.html
  style.css
admin/
  README.txt
```

## Déploiement (GitHub → Vercel)
1. Téléverse **ce dossier** sur GitHub (les dossiers `public/` et `admin/` doivent être à la racine du dépôt).
2. Sur Vercel → **Import depuis GitHub** → choisis le repo.
3. Écran des paramètres (zone grise) :
   - **Framework Preset** : Other
   - **Commande d’installation** : *(vide)*
   - **Commande de build** : *(vide)*
   - **Répertoire de sortie** : `public`
   - **Dossier racine** : *(vide)*
4. Clique **Déployer**.

> Note : aucun `vercel.json` requis pour ce site statique minimal.

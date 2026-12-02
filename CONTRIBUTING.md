# Contribuer au portfolio du Bénin

Merci de vouloir contribuer ! Ajouter votre portfolio prend moins de 5 minutes.

## Ajouter votre portfolio

1. **Fork** le dépôt [JacobGomez325/benin-portfolio-v2](https://github.com/JacobGomez325/benin-portfolio-v2) (une ⭐ pour soutenir le projet, c'est toujours apprécié).

2. **Clonez** votre fork, puis créez une branche : `add/votre-nom`

3. **Ajoutez votre profil dans `data/users.ts`**, dans le tableau `usersDev`, juste avant `];` :

```typescript
{
  name: "John Doe",
  link: "https://johndoe.com",
  linkSlug: "johndoe.dev",
  tags: [Category.Frontend, Category.Backend],
  technology: [FrontendTechnology.HTML, FrontendTechnology.CSS, FrontendTechnology.VueJS],
  description: "Développeur Frontend, je travaille avec #vue #nuxt",
  socials: {
    twitter: "johndoe",
    github: "johndoe",
    linkedin: "johndoe",
  },
},
```

4. **Commit, push et ouvrez une PR** — elle sera revue puis mergée.

## Les champs

- `name` : votre nom.
- `link` : le lien à mettre en avant (portfolio, LinkedIn…) — toujours avec `https://`.
- `linkSlug` : le texte affiché à la place de l'URL.
- `tags` : vos **domaines** (enum `Category` dans `types/categorie.type.ts`) — pas les technologies.
- `technology` : les technologies que vous utilisez (enums dans `types/technologies.type.ts`).
- `description` : une courte phrase sur vous.
- `socials` : **identifiants** uniquement (`"johndoe"`, pas d'URL), optionnel.

## Bonnes pratiques

- Le code est 100 % typé : respectez le format, sinon le build casse.
- Votre technologie manque dans la liste ? Ajoutez-la dans `types/technologies.type.ts` en respectant le format de l'enum.
- Réseaux sociaux : laissez `""` si vous n'en avez pas, ou retirez la clé — tout est optionnel.
- **N'oubliez pas la virgule `,` après votre entrée** (le tableau doit rester valide).

## Vérifier en local

```bash
npm install
npm run dev
```

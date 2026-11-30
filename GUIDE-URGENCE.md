# Landing page SIMI 2026 : guide d'urgence

Page en ligne : **https://salon-simi-2026.vercel.app/rdv**

Les demandes de rappel arrivent dans le Google Form **« Leads SIMI 2026 »** (onglet Réponses, ou le Google Sheet qui lui est relié).

---

## 1. La page ne marche plus : solution de secours immédiate

Le Google Form fonctionne seul, sans la page. Partagez ce lien (ou faites-en un QR code) :

https://docs.google.com/forms/d/e/1FAIpQLSdqTEeX6jia2wYlow0HJlSHfhtle9rzRLs3vnHvw3olFI4L9g/viewform

Les réponses arrivent au même endroit.

## 2. Modifier un texte de la page

1. Ouvrez le dépôt GitHub de la page, https://github.com/clarahabchii/salon-simi-2026, et connectez-vous.
2. Cliquez sur **index.html**, puis sur l'icône **crayon** (« Edit this file ») en haut à droite.
3. Trouvez le texte à changer avec **Ctrl+F** (Cmd+F sur Mac). Modifiez **seulement le texte visible**, sans toucher aux `<balises>` ni aux guillemets.
4. Cliquez sur **Commit changes…**, puis encore sur **Commit changes**.
5. Attendez environ 1 minute et rechargez la page en ligne : la modification est visible.

### Changements les plus probables

| Je veux… | Je cherche (Ctrl+F) | Je fais |
|---|---|---|
| Afficher le numéro de stand | `const STAND` | Je mets le numéro entre les guillemets : `const STAND = "B42";` |
| Renommer un choix du formulaire | le texte du choix, ex. `Property management` | Je le change **aux 2 endroits** de la ligne : dans `value="…"` et entre `<span>…</span>` |
| Changer les dates / le lieu | `déc. 2026` ou `Porte de Versailles` | Je change le texte |
| Changer le texte d'introduction | `class="intro"` | Je change le texte de ce paragraphe |

## 3. J'ai fait une erreur et la page est cassée

1. Sur GitHub, ouvrez **index.html**, puis cliquez sur **History** (l'horloge en haut à droite).
2. Cliquez sur la version **d'avant** votre modification, puis sur les **…** → **View file**.
3. Cliquez sur l'icône **copier** (« Copy raw file »).
4. Revenez sur **index.html** → crayon → sélectionnez tout le texte (Ctrl+A) → collez → **Commit changes**.

En attendant, utilisez le lien de secours du point 1.

## 4. Ce qu'il ne faut pas toucher

- La ligne `GOOGLE_FORM_PREFILL_LINK` : c'est elle qui envoie les demandes vers le Google Form.
- Les mots `name="…"` dans le formulaire.
- Les fichiers `vercel.json` et `joya-logo-white.png`.

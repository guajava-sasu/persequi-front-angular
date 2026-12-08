# Guide pour construire son propre design system

Ce document rassemble les composants, les règles d’architecture et les ressources nécessaires pour créer un design system indépendant de Material UI.

Les principales références étudiées sont :

- [shadcn/ui](https://ui.shadcn.com/docs)
- [Chakra UI](https://www.chakra-ui.com/docs)
- [Panda CSS](https://panda-css.com/docs)
- [Bootstrap](https://getbootstrap.com/docs/5.3/components/)

## 1. Philosophie des différentes références

| Référence | Philosophie |
|---|---|
| shadcn/ui | Composants copiables et entièrement personnalisables |
| Chakra UI | Composants accessibles avec tokens, recettes et variantes |
| Panda CSS | Tokens, patterns et génération CSS typée |
| Bootstrap | Composants pragmatiques avec classes de base et modificateurs |

L’objectif n’est pas de copier une bibliothèque existante. Il faut surtout reprendre leurs bonnes pratiques :

- tokens centralisés ;
- composants accessibles ;
- variantes cohérentes ;
- documentation interactive ;
- thèmes clair et sombre ;
- composants composables ;
- états complets ;
- tests visuels et fonctionnels.

## 2. Fondations du design system

Ne pas commencer directement par les boutons. Les composants doivent utiliser un socle commun.

### 2.1 Design tokens

Les tokens sont les valeurs centralisées utilisées par tous les composants.

#### Couleurs

- `primary`
- `secondary`
- `success`
- `warning`
- `danger`
- `info`
- `neutral`
- `background`
- `surface`
- `foreground`
- `muted`
- `border`

#### Tokens sémantiques

Les composants doivent utiliser les tokens sémantiques plutôt que des couleurs brutes.

- `text.default`
- `text.muted`
- `text.disabled`
- `surface.default`
- `surface.elevated`
- `action.primary`
- `action.secondary`
- `feedback.success`
- `feedback.warning`
- `feedback.error`

Exemple :

```css
/* À éviter dans un composant */
color: blue;

/* À privilégier */
color: var(--color-action-primary);
```

#### Autres tokens

- typographies ;
- familles de polices ;
- tailles de texte ;
- graisses ;
- hauteurs de ligne ;
- espacements ;
- rayons de bordure ;
- ombres ;
- bordures ;
- transitions ;
- durées d’animation ;
- niveaux de `z-index` ;
- breakpoints responsive ;
- hauteurs des champs ;
- tailles d’icônes ;
- largeurs maximales des conteneurs.

Prévoir dès le départ :

- thème clair ;
- thème sombre ;
- thème de marque ou de client si nécessaire ;
- mode contraste élevé si nécessaire.

### 2.2 Primitives de layout

- `Box`
- `Stack`
- `HStack`
- `VStack`
- `Grid`
- `GridItem`
- `Flex`
- `Container`
- `Center`
- `Spacer`
- `AspectRatio`
- `Divider`
- `Separator`
- `ScrollArea`
- `Resizable`
- `Sticky`
- `VisuallyHidden`

### 2.3 Typographie

- `Heading`
- `Text`
- `Label`
- `Caption`
- `Code`
- `Kbd`
- `Link`
- `Blockquote`
- `List`
- `Typography`

Styles typographiques recommandés :

- `display`
- `title`
- `heading`
- `body`
- `label`
- `caption`
- `overline`

### 2.4 Icônes et médias

- `Icon`
- `IconButton`
- `Avatar`
- `AvatarGroup`
- `Image`
- `ImagePlaceholder`
- `Logo`
- `Badge`
- `StatusIndicator`

## 3. Liste des composants à implémenter

## 3.1 Actions et boutons

- `Button`
- `IconButton`
- `ButtonGroup`
- `ButtonToolbar`
- `SplitButton`
- `LinkButton`
- `CloseButton`
- `Toggle`
- `ToggleGroup`

### Variantes de bouton

- `primary`
- `secondary`
- `outline`
- `ghost`
- `link`
- `danger`
- `success`
- `neutral`

### États obligatoires

- normal ;
- hover ;
- focus visible ;
- active ;
- disabled ;
- loading ;
- icône à gauche ;
- icône à droite ;
- icône seule ;
- pleine largeur.

Exemple d’API :

```html
<Button
  variant="primary"
  size="medium"
  loading="true"
  disabled="false"
>
  Enregistrer
</Button>
```

## 3.2 Formulaires

### Champs

- `Field`
- `Label`
- `HelperText`
- `ErrorMessage`
- `Input`
- `Textarea`
- `PasswordInput`
- `NumberInput`
- `SearchInput`
- `InputGroup`
- `InputAddon`
- `InputPrefix`
- `InputSuffix`
- `InputOTP`
- `FileUpload`

### Sélections

- `Checkbox`
- `CheckboxGroup`
- `Radio`
- `RadioGroup`
- `Switch`
- `Select`
- `NativeSelect`
- `Combobox`
- `Autocomplete`
- `MultiSelect`
- `DatePicker`
- `DateRangePicker`
- `TimePicker`
- `Calendar`
- `Slider`
- `RangeSlider`
- `SegmentedControl`

Chaque champ doit gérer :

- valeur vide ;
- valeur valide ;
- erreur ;
- avertissement ;
- désactivé ;
- lecture seule ;
- obligatoire ;
- chargement ;
- focus ;
- aide contextuelle.

Le composant `Field` doit centraliser le label, l’aide et l’erreur :

```html
<label>
  <span>Adresse email</span>
  <input aria-describedby="email-help email-error" />
  <small id="email-help">Utilisée uniquement pour la connexion.</small>
  <small id="email-error">Adresse invalide.</small>
</label>
```

## 3.3 Affichage des données

### Présentation

- `Card`
- `Panel`
- `Callout`
- `Badge`
- `Tag`
- `Chip`
- `Pill`
- `Stat`
- `Metric`
- `EmptyState`
- `Skeleton`
- `Spinner`
- `Progress`
- `CircularProgress`
- `Timeline`
- `List`
- `ListItem`
- `Tree`
- `DescriptionList`

### Table et DataTable

Une table complète doit prévoir :

- en-tête ;
- cellules ;
- lignes sélectionnables ;
- tri ;
- filtre ;
- pagination ;
- recherche ;
- colonnes redimensionnables ;
- colonnes masquables ;
- sélection multiple ;
- lignes extensibles ;
- état vide ;
- état de chargement ;
- état d’erreur ;
- en-tête sticky ;
- comportement responsive ;
- densités `compact`, `normal`, `comfortable` ;
- actions par ligne ;
- navigation au clavier.

Exemple d’API :

```html
<DataTable
  [data]="users"
  [columns]="columns"
  [sortable]="true"
  [selectable]="true"
  [pagination]="true"
  emptyMessage="Aucun utilisateur"
></DataTable>
```

La table est un composant complexe à part entière. Il ne faut pas la réduire à un simple tableau auquel on ajoute du CSS.

## 3.4 Navigation

- `Navbar`
- `Header`
- `Footer`
- `Sidebar`
- `NavigationMenu`
- `Breadcrumb`
- `Tabs`
- `TabList`
- `Tab`
- `TabPanel`
- `Pagination`
- `Stepper`
- `Menu`
- `MenuItem`
- `DropdownMenu`
- `ContextMenu`
- `Menubar`
- `CommandPalette`
- `BackToTop`
- `SkipLink`

Prévoir :

- navigation clavier ;
- focus visible ;
- état actif ;
- responsive mobile ;
- menus ouverts et fermés ;
- support des lecteurs d’écran ;
- URL synchronisée pour les onglets importants.

## 3.5 Overlays et composants temporaires

- `Dialog`
- `Modal`
- `AlertDialog`
- `Drawer`
- `Sheet`
- `Popover`
- `Tooltip`
- `HoverCard`
- `Dropdown`
- `ContextMenu`
- `Toast`
- `Snackbar`
- `Banner`
- `Lightbox`

Différences à respecter :

| Composant | Usage |
|---|---|
| Dialog | Information ou formulaire |
| AlertDialog | Confirmation bloquante |
| Drawer | Panneau latéral |
| Popover | Contenu contextuel |
| Tooltip | Information très courte |
| Toast | Notification non bloquante |
| Banner | Information persistante |

Pour les dialogs, gérer :

- focus initial ;
- focus trap ;
- fermeture avec `Escape` ;
- retour du focus à l’élément d’origine ;
- `aria-labelledby` ;
- `aria-describedby` ;
- comportement mobile.

## 3.6 Feedback et états applicatifs

- `Alert`
- `Banner`
- `Toast`
- `Notification`
- `InlineMessage`
- `ErrorState`
- `LoadingState`
- `Skeleton`
- `Spinner`
- `Progress`
- `Result`
- `Status`
- `Retry`
- `Confirmation`

États à couvrir :

- chargement initial ;
- chargement partiel ;
- sauvegarde en cours ;
- succès ;
- erreur ;
- absence de données ;
- absence de résultats ;
- accès interdit ;
- contenu indisponible ;
- erreur réseau.

## 3.7 Composants métier génériques

À ajouter seulement après les composants fondamentaux :

- `UserPicker`
- `DateRangeFilter`
- `FilterBar`
- `SearchAndFilter`
- `FileManager`
- `FilePreview`
- `CommentBox`
- `RichTextEditor`
- `CommandBar`
- `BulkActions`
- `ActivityFeed`
- `AuditLog`
- `DashboardCard`
- `Kanban`
- `CalendarView`
- `ChartContainer`

Ces composants doivent rester génériques. Les règles métier doivent rester dans l’application qui utilise le design system.

## 4. Variantes et API communes

Chaque composant doit suivre une logique similaire :

```ts
type Size = 'small' | 'medium' | 'large';
type Variant = 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger';
type Radius = 'none' | 'small' | 'medium' | 'full';
```

Chaque composant doit documenter :

| Élément | Exemple |
|---|---|
| Variantes | `primary`, `secondary`, `danger` |
| Tailles | `sm`, `md`, `lg` |
| États | `hover`, `focus`, `disabled`, `loading` |
| Slots | icône gauche, contenu, icône droite |
| Accessibilité | clavier, ARIA, focus |
| Responsive | comportement mobile |
| Événements | click, change, close |
| Composition | composants enfants autorisés |

Panda CSS appelle cette approche des **recipes** : les tailles, variantes et combinaisons sont déclarées au même endroit au lieu d’être dispersées dans le CSS.

## 5. Architecture recommandée

```text
design-system/
├── tokens/
│   ├── colors
│   ├── spacing
│   ├── typography
│   └── themes
├── primitives/
│   ├── layout
│   ├── typography
│   └── icons
├── components/
│   ├── button
│   ├── input
│   ├── field
│   ├── dialog
│   └── table
├── patterns/
│   ├── filter-bar
│   ├── form-layout
│   └── empty-state
├── utilities/
│   ├── focus
│   ├── responsive
│   └── accessibility
└── documentation/
```

### Avec Angular

Recommandations :

- composants standalone ;
- `ControlValueAccessor` pour les champs de formulaire ;
- Angular CDK pour overlay, focus trap, portal et accessibilité ;
- Storybook pour documenter les composants ;
- tests unitaires ;
- tests d’accessibilité ;
- tests visuels ;
- package séparé pour le design system ;
- application de démonstration séparée.

## 6. Ordre d’implémentation

### Phase 1 — Socle

1. Tokens
2. Thème clair
3. Thème sombre
4. Typographie
5. Icônes
6. Layout
7. Focus et accessibilité
8. Documentation Storybook

### Phase 2 — Composants prioritaires

1. `Button`
2. `IconButton`
3. `Input`
4. `Field`
5. `Select`
6. `Checkbox`
7. `Radio`
8. `Switch`
9. `Alert`
10. `Badge`
11. `Card`
12. `Dialog`
13. `Toast`
14. `Tabs`
15. `Table`
16. `Pagination`

### Phase 3 — Composants avancés

1. `Combobox`
2. `DatePicker`
3. `CommandPalette`
4. `Drawer`
5. DataTable avancée
6. `FileUpload`
7. `Stepper`
8. Menus complets
9. Charts
10. Patterns métier

## 7. Templates GitHub utiles

### Angular

#### 4sh/starter-angular

[https://github.com/4sh/starter-angular](https://github.com/4sh/starter-angular)

Le template le plus proche d’un design system Angular moderne sans dépendance à Material UI.

Points intéressants :

- Angular ;
- Storybook ;
- tokens de design ;
- variables CSS ;
- composants accessibles ;
- Angular CDK ;
- styles SCSS personnalisés ;
- documentation par composant.

#### PrabakarKaruppasamy/angular-design-system

[https://github.com/PrabakarKaruppasamy/angular-design-system](https://github.com/PrabakarKaruppasamy/angular-design-system)

Base Angular avec Nx, Storybook et Tailwind.

Exemples présents :

- Button ;
- Input ;
- Badge ;
- Card ;
- Modal.

#### DavidXakia/design-system-poc

[https://github.com/DavidXakia/design-system-poc](https://github.com/DavidXakia/design-system-poc)

Bon projet pédagogique pour comprendre :

- tokens SCSS ;
- variables CSS ;
- thème clair et sombre ;
- Style Dictionary ;
- composants avec signals ;
- Storybook ;
- application Angular de démonstration.

#### Everton-lacerda/ds-nx-angular-monorepo

[https://github.com/Everton-lacerda/ds-nx-angular-monorepo](https://github.com/Everton-lacerda/ds-nx-angular-monorepo)

Base pour organiser un design system Angular sous forme de monorepo Nx.

### Général et Storybook

#### storybookjs/design-system

[https://github.com/storybookjs/design-system](https://github.com/storybookjs/design-system)

Exemple officiel d’organisation et de documentation d’un design system avec Storybook.

#### XOP/design-system-starter

[https://github.com/XOP/design-system-starter](https://github.com/XOP/design-system-starter)

Intéressant pour :

- documentation Storybook ;
- tokens ;
- tests visuels ;
- organisation de composants ;
- captures multi-navigateurs.

### React, mais utile pour l’architecture

#### frankvx97/ds-starter

[https://github.com/frankvx97/ds-starter](https://github.com/frankvx97/ds-starter)

Très bon exemple de chaîne :

```text
Tokens JSON → Style Dictionary → CSS variables → composants → Storybook
```

Il présente aussi une organisation `atoms`, `molecules`, `organisms`.

#### mbz7/design-system-2026

[https://github.com/mbz7/design-system-2026](https://github.com/mbz7/design-system-2026)

Exemple compact avec :

- tokens primitifs ;
- tokens sémantiques ;
- thèmes clair et sombre ;
- Style Dictionary ;
- Button ;
- Tag ;
- Input ;
- Card ;
- Storybook ;
- tests.

## 8. Recommandation pour démarrer

Pour un projet Angular, partir de :

[4sh/starter-angular](https://github.com/4sh/starter-angular)

Puis étudier :

[DavidXakia/design-system-poc](https://github.com/DavidXakia/design-system-poc)

Ne pas copier tous les composants. Conserver surtout :

- l’architecture ;
- le système de tokens ;
- les thèmes ;
- la documentation Storybook ;
- la stratégie de tests ;
- la gestion de l’accessibilité ;
- la séparation entre composants et application de démonstration.

Structure cible possible :

```text
design-system/
├── tokens/
│   ├── colors.json
│   ├── spacing.json
│   ├── typography.json
│   └── semantic.json
├── styles/
│   ├── theme-light.scss
│   ├── theme-dark.scss
│   └── global.scss
├── projects/
│   └── design-system/
│       └── src/lib/
│           ├── button/
│           ├── input/
│           ├── field/
│           ├── dialog/
│           ├── table/
│           └── card/
├── storybook/
└── apps/
    └── showcase/
```

## 9. Règle de qualité

Ne pas commencer avec 100 composants.

Commencer avec environ 20 composants très solides, une API cohérente, une excellente accessibilité, des états complets, une documentation interactive et des tests.

Un bouton incomplet entouré de 40 composants reste un mauvais design system. Un bouton, un champ, un dialog et une table bien conçus constituent déjà une excellente base.

---
title: Constructeur Intl.PluralRules()
short-title: Intl.PluralRules()
slug: Web/JavaScript/Reference/Global_Objects/Intl/PluralRules/PluralRules
l10n:
  sourceCommit: 42d98fed2b93ad7f7efd643a2965c61e913dbe06
---

Le constructeur **`Intl.PluralRules()`** permet de créer des objets {{JSxRef("Intl.PluralRules")}}.

## Syntaxe

```js-nolint
new Intl.PluralRules()
new Intl.PluralRules(locales)
new Intl.PluralRules(locales, options)
```

> [!NOTE]
> `Intl.PluralRules()` ne peut être construit qu'avec {{JSxRef("new")}}. Tenter de l'appeler sans `new` génère une {{JSxRef("TypeError")}}.

### Paramètres

- `locales` {{Optional_Inline}}
  - : Une chaîne de caractères avec une {{Glossary("BCP 47 language tag", "balise de langue BCP 47")}} ou une instance de {{JSxRef("Intl.Locale")}}, ou un tableau de tels identifiants de locale. La locale par défaut de l'environnement d'exécution est utilisée lorsque `undefined` est passé ou lorsqu'aucun des identifiants de locale définis n'est pris en charge. Pour la forme générale et l'interprétation de l'argument `locales`, voir [la description du paramètre sur la page principale de `Intl`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl#argument_locales).
- `options` {{Optional_Inline}}
  - : Un objet contenant les propriétés suivantes, dans l'ordre dans lequel elles sont récupérées (toutes sont optionnelles)&nbsp;:
    - `localeMatcher`
      - : L'algorithme de correspondance de locale à utiliser. Les valeurs possibles sont `"lookup"` et `"best fit"`&nbsp;; la valeur par défaut est `"best fit"`. Pour plus d'informations sur cette option, voir [Identification et négociation de la locale](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl#identification_et_négociation_de_locale).
    - `type`
      - : Le type à utiliser. Les valeurs possibles sont&nbsp;:
        - `"cardinal"` (par défaut)
          - : Pour les nombres cardinaux (se référant à la quantité de choses).
        - `"ordinal"`
          - : Pour les nombres ordinaux (se référant à l'ordre ou au classement des choses, par exemple «&nbsp;1er&nbsp;», «&nbsp;2e&nbsp;», «&nbsp;3e&nbsp;» en français).

    `Intl.PluralRules()` prend en charge un certain nombre d'options de `Intl.NumberFormat()`. Elles garantissent qu'un nombre formaté par `NumberFormat` et le mot pluriel sélectionné en fonction de ce nombre peuvent être combinés pour former une phrase grammaticale.

    Les options suivantes ont la même signification que les [options de notation de `Intl.NumberFormat()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#autres_options)&nbsp;:
    - `notation`
      - : La mise en forme qui doit être affichée pour le nombre. Les valeurs possibles sont&nbsp;:
        - `"standard"` (par défaut)
          - : Mise en forme standard des nombres.
        - `"scientific"`
          - : Retourne l'ordre de grandeur pour le nombre formaté.
        - `"engineering"`
          - : Retourne l'exposant de dix lorsqu'il est divisible par trois.
        - `"compact"`
          - : Une chaîne de caractères représentant l'exposant&nbsp;; par défaut, la forme «&nbsp;short&nbsp;» est utilisée.
    - `compactDisplay`
      - : Utilisé uniquement lorsque `notation` est `"compact"`. Les valeurs possibles sont `"short"` et `"long"`&nbsp;; la valeur par défaut est `"short"`.

    Les options suivantes ont la même signification que les [options de chiffres de `Intl.NumberFormat()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#options_de_chiffres)&nbsp;:
    - `minimumIntegerDigits`
    - `minimumFractionDigits`
    - `maximumFractionDigits`
    - `minimumSignificantDigits`
    - `maximumSignificantDigits`
    - `roundingPriority`
    - `roundingIncrement`
    - `roundingMode`
    - `trailingZeroDisplay`

    L'option `style` de `Intl.NumberFormat` est toujours supposée être `"decimal"`.

### Exceptions

- {{JSxRef("RangeError")}}
  - : Levée si `locales` ou `options` contiennent des valeurs invalides.
- {{JSxRef("TypeError")}}
  - : Levée si `roundingIncrement` n'est pas `1` et est combiné soit avec un arrondi basé sur le nombre de chiffres significatifs, soit avec un `roundingPriority` autre que `"auto"`.

## Exemples

### Utilisation simple

L'utilisation de base sans définir de locale, `select()` retourne une catégorie de pluriel pour la locale par défaut et avec les options par défaut.
Cela permet de distinguer les formes du singulier et du pluriel, par exemple «&nbsp;chien&nbsp;» et «&nbsp;chiens&nbsp;».

```js
const pr = new Intl.PluralRules();

pr.select(0); // 'autre' si en anglais américain

pr.select(1); // 'un' si en anglais américain

pr.select(2); // 'autre' si en anglais américain
```

### Mise en forme d'ordinaux

Les résultats peuvent être personnalisés avec l'argument `options` qui possède une propriété `type` qu'on peut fixer à `ordinal`. Cela s'avère utile pour déterminer l'indicateur ordinal (par exemple en anglais où il y a des variations entre «&nbsp;1st&nbsp;», «&nbsp;2nd&nbsp;», «&nbsp;3rd&nbsp;», «&nbsp;4th&nbsp;», «&nbsp;42nd&nbsp;» et ainsi de suite).

```js
const pr = new Intl.PluralRules("en-US", { type: "ordinal" });

const suffixes = new Map([
  ["one", "st"],
  ["two", "nd"],
  ["few", "rd"],
  ["other", "th"],
]);
const formatOrdinals = (n) => {
  const rule = pr.select(n);
  const suffix = suffixes.get(rule);
  return `${n}${suffix}`;
};

formatOrdinals(0); // '0th'
formatOrdinals(1); // '1st'
formatOrdinals(2); // '2nd'
formatOrdinals(3); // '3rd'
formatOrdinals(4); // '4th'
formatOrdinals(11); // '11th'
formatOrdinals(21); // '21st'
formatOrdinals(42); // '42nd'
formatOrdinals(103); // '103rd'
```

### Utiliser la notation

L'option `notation` affecte la forme plurielle utilisée, car elle peut introduire des différences de formulation dans le contexte. Considérons l'affichage d'une quantité en français. Elle peut être l'une des suivantes&nbsp;:

- `{value} croissant` - croissant au singulier (`one`)
- `{value} croissants` - croissants au pluriel (`other`)
- `{value} de croissants` - croissants au pluriel utilisés avec un mot de mesure, comme en anglais «&nbsp;un sac de croissants&nbsp;» (`many`)

Sans passer l'option `notation`, `PluralRules` suppose que vous formatez toujours le nombre avec `notation: "standard"`, où les nombres sont affichés en entier&nbsp;:

```js
const pr = new Intl.PluralRules("fr-FR");
const nf = new Intl.NumberFormat("fr-FR");
const formats = new Map([
  ["one", "croissant"],
  ["other", "croissants"],
  ["many", "de croissants"],
]);

function getLabel(value) {
  return `${nf.format(value)} ${formats.get(pr.select(value))}`;
}

console.log(getLabel(1)); // 1 croissant
console.log(getLabel(10)); // 10 croissants
console.log(getLabel(1000000)); // 1 000 000 de croissants (prononcé "un million de croissants")
console.log(getLabel(1100000)); // 1 100 000 croissants (prononcé "un million cent mille croissants")
```

Si vous voulez formater 1100000 comme «&nbsp;1,1 million&nbsp;» à la place (en utilisant `notation: "compact"`), alors vous avez un problème&nbsp;: «&nbsp;1,1 million croissants&nbsp;» est grammaticalement incorrect en français&nbsp;; vous devez dire «&nbsp;1,1 million _de_ croissants&nbsp;» parce que «&nbsp;million&nbsp;» est aussi un mot de mesure. Vous devez indiquer à `PluralRules` que vous formatez le nombre de cette manière&nbsp;:

```js
const sharedOptions = { notation: "compact", compactDisplay: "long" };
const pr = new Intl.PluralRules("fr-FR", sharedOptions);
const nf = new Intl.NumberFormat("fr-FR", sharedOptions);
const formats = new Map([
  ["one", "croissant"],
  ["other", "croissants"],
  ["many", "de croissants"],
]);

function getLabel(value) {
  return `${nf.format(value)} ${formats.get(pr.select(value))}`;
}

console.log(getLabel(1)); // 1 croissant
console.log(getLabel(10)); // 10 croissants
console.log(getLabel(1000000)); // 1 million de croissants
console.log(getLabel(1100000)); // 1,1 million de croissants
```

> [!NOTE]
> Il n'existe aucun cas connu où `compactDisplay` affecte la sélection du pluriel, mais vous devez garder les options passées à `NumberFormat` et `PluralRules` cohérentes, comme démontré ci-dessus.

La même chose se produit avec `notation` définie sur `"scientific"` ou `"engineering"`. Par exemple, avec `notation: "scientific"`, vous obtenez respectivement «&nbsp;1E0 croissant&nbsp;», «&nbsp;1E1 croissants&nbsp;», «&nbsp;1E6 de croissants&nbsp;» et «&nbsp;1,1E6 de croissants&nbsp;».

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Intl.PluralRules")}}
- L'objet natif {{JSxRef("Intl")}}

#Les Règles

TextWheel propose une notation universelle pour des règles transformation de chaîne de caractères.

Ces règles servent à remplacer de manière descriptive un code impératif de la forme :

```php
if (strpos(…) AND preg_match(……)) {
    $texte = str_replace(……… );
    $texte = preg_replace(……… );
    $texte = function($texte);
}
```

## Cas simple

On définit une règle en yaml comme suit

```yml
<name>:
    type: <type>
    replace: <replace>
    match: <match>
```

Pour le nom (`<name>`), on peut utiliser la notation Yaml des séquences (`-`).

Il existe 4 types de remplacement possibles:

1. "all" qui remplace le texte d'entrée par une chaine de caractère. Cas spécial, si cette chaine contient le code ``, le texte d'origine sera inséré à la place de ce code, autant de fois qu'on trouve l’occurrence de ce code.
2. "preg" qui remplace, via les fonctions pcre, un ou plusieurs motifs (regexp) par une ou plusieurs chaine. C'est le type de remplacement par défaut.
3. "split" ne fonctionne qu'avec une fonction de callback (voir plus bas). Si on définit une règle de ce type sans callback, une exception PHP est envoyée lors de l'appel à la méthode replace().
4. "str" fonctionne comme le type preg, mais emploie la fonction str_replace(), donc les chaines de recherche ne sont pas des regexp. Une série de tests sur les chaines de recherches et de remplacements permet de substituer strtr() à str_replace(). <match> et <replace> doivent être des tableaux de caractères de même dimension.

De plus un fallback "identity" restitue le texte sans transformation. On tombe dans ce cas si on n'a pas spécifié un des 4 types connus ou si <replace> n'est pas définie. Dans un cadre plus complexe (les sous-règles), cette règle sera "désactivée".

Comme il y a un type par défaut, cette propriété n'est pas obligatoire.

La propriété <replace> peut prendre plusieurs formes

* une chaine de caractères : pour remplacer **un** motif par **cette** chaîne
* un tableau de chaines de caractères : pour remplacer plusieurs motifs
* un nom de fonction (is_callback)
* du code (create_replace)
* un tableau de subwheels (is_wheel)
* un fichier (*.ya?ml)

La propriété <match> n'est pas utilisée quand on est dans le cas du type "all". Dans la très grande majorité des autres cas, c'est une chaine, mais ça peut aussi être un tableau de chaine, qui doit être couplé à <replace>.

## Les conditions

Une première optimisation de textwheel consiste à évaluer une condition d'application d'un remplacement sur un texte. Ces conditions, optionnelles, sont définies de la manière suivante en yaml

```yml
<nom>:
    match: <match>
    replace: <replace>
    if_<type> : <condition>
```

Il y a 4 types de condition, vérifiées dans l'ordre de priorité suivant :

1. if_chars: la condition est un ensemble de caractères. Le remplacement sera appliqué si au moins un des caractères est trouvé dans le texte d'entrée.
2. if_match: la condition est une regexp. Le replacement sera appliqué si preg_match() ne renvoie pas faux.
3. if_str:  la condition est une chaine de caractère qu'on cherche dans le texte d'entrée via strpos().
4. if_stri: idem que ci-dessus, mais avec stripos().

Si l'une d'elle est invalidée, le remplacement n'est pas appliqué.

Il y a un test qui transforme une "if_str" en "if_stri" à l'initialisation de la règle si la condition n'implique que des caractères alphanumériques (on compare strtolower() et strtoupper() qui doivent être différent). Si on définit ces 2 conditions et que "if_str" est optimisée (devient "if_stri"), elle remplace la condition "if_stri". On ne peut donc pas utiliser "if_str" pour vérifié la présence d'une chaine de caractère sensible à la casse.

Si plusieurs condition du même type sont définie, le parsing avec Yaml n'en fait ressortir qu'une seule, a priori la dernière.

Enfin, pour les sous-règles, Une condition testée négative pour une règle fait sauter l'application de ses sous-règles.

## Utilisation avancée

### les callbacks

Il est possible de préciser avec la propriété "is_callback" que le remplacement va faire appel à une fonction, qui peut être native ou définie quelque part dans le code. Le nom de la fonction est alors précisé par la propriété <replace>. C'est amusant, mais il suffit de lui donner n'importe quelle valeur pour activer le callback, par exemple "is_callback: No" fonctionne :) Si "is_callback" est définie, <replace> doit impérativement être une chaine de caractère.

1. la fonction callback de "all" prend le texte d'entrée en paramètre et retourne un texte en sortie. Actuellement seule une fonction définie hors classe d'objet et dans le namespace par défaut peut être appelé ainsi. Pour faire appel à une méthode statique d'une classe ou une fonction définie dans un namespace, il faudra utiliser $function = <replace>; call_user_func($function, <text>)
2. la fonction callback de "preg" est passée en paramètre de preg_replace_callback()
3. la fonction callback de "split" peut utiliser optionnellement une propriété supplémentaire "glue". Il y a une vérification particulière pour <match> et <glue> qui envoie une exception PHP si ces propriétés sont des tableaux. Le texte d'entrée est divisé en un tableau de sous-chaines, le séparateur recherché est <match>. Pour chaque sous-chaine, on applique la fonction définie par <replace>, puis le texte est ré-assemblé en mettant <glue> si elle définie sinon <match> entre chaque sous-chaine. En gros, c'est le cas all+callback mais avec un <match>. On peut imaginer que si "all" pouvait utiliser un <match> on ferait la même chose. C'est peut-être redondant...
4. la fonction callback de "str", comme pour "split", le texte d'entrée est divisé en un tableau de sous-chaines, le séparateur recherche est <match>. Mais contrairement à ci-dessus, la fonction <replace> est appliquée au séparateur <match> avant de ré-assembler le texte donc les sous-chaines n'on pas été altérées. Une condition implicite permet d'appliquer la règle seulement si <match> est trouvée au moins une fois dans le texte via strpos().

### la propriété create_replace

Si définie, avec n'importe qu'elle valeur, le remplacement est transformé en callback et la valeur de <replace> devient le code d'une fonction lambda (actuellement générée via `create_function`) qui sera peut-être à remplacer par la notation
```php
$code = $replace;
$replace = function ($m) use ($code) {
  return eval($code);
};
```
Mais l'utilisation de eval() n'est plus optimale que l'emploi de `create_function`...

C'est donc une sorte de `closure` où la propriété <replace> doit contenir le code d'une fonction anonyme qui sera créée à l'initialisation de la règle.

A priori une règle qui est définie avec create_replace ne peut pas être en même temps avoir des sous-règles. les sous-règle qu'on trouve dans un <replace> (et si is_wheel est valorisé) passe par une étape de compilation pour créer une fonction qui sera appelée en callback pour effectuer un replacement global.

Ce n'est pas utlisé pour SPIP, mais un test existe. par contre is_wheel est très utilisé.

Le contenu de la variable $m dans le code dépend du type de remplacement défini
* all $m repsésente le $text
* preg $m le tableau de matches de la regexp <match>
* split $m chaque sous-chaine issue du découpage par <match> du texte
* str $m la valeur de <match>

cela vaut aussi pour is_callback, évidement. D'ailleurs, une règle avec la propriété `create_replace` force l'emploi de la version callback d'un replacement.

### les sous-règles (ou subwheels)

Il y a 2 notions a prendre en compte.

1. subwheels. Une propriété `is_wheel` d'une règle transforme le tableau de <replace>, qu'il soit défini en tant que tel ou issu du chargement d'un autre fichier yaml, en ensemble de règles (ruleset). C'est récursif.
2. ruleset. Au chargement d'un fichier yaml dans lequel on trouve plusieurs définitions de règle de même niveau, on en fait des règles qui seront appliquées successivement.

Pour gérer les priorité entre règle, une propriété `priority` qui attend une valeur numérique, permet le tri (par ordre croissant) avant l'application des règles d'un même niveau.
Le répertoire `engine/` contient 3 fichiers définissant des classes

* `textwheel.php` requiert `textwheelruleset.php`
  * TextWheel
  * TextWheelDebug qui étend TextWheel
* `textwheelrule.php`
  * TextWheelRule
* `textwheelruleset.php` requiert `textwheelrule.php`
  * TextWheelDataSet
  * TextWheelRuleSet qui étend TextWheelDataSet

**TextWheelRule** contient une liste de propriétés, un constructeur qui hydrate dynamiquement les propriétés depuis un tableau associatif, une méthode protégée pour lancer une exception PHP si certaines valeurs sont invalides.

**TextWheelRuleSet** gère un tableau de TextWheelRule pouvant être trié avec la méthode `sort()`

**TextWheelDataSet** est chargé de transformer un fichier yaml en TextWheelRuleSet.

**TextWheel** contient les fonctions correspondant aux types de règles, gère les conditions, appliquent ces règles si les tests de conditions sont valides, initialise et compile les règles en code.

**TextWheelDebug** permet d'afficher des données de profilage de l'exécution de règles à tester.

* La dépendance à SPIP est encore forte : chacun de ces 3 fichiers commence par ```php
if (!defined('_ECRIRE_INC_VERSION')) return;
```: Si SPIP n'est pas présent, aucune classe n'est déclarée.
* Le profilage appelle la fonction `spip_htmlspecialchars($r)`
* Le parsing yaml passe par l'appel une implémentation SPIP 

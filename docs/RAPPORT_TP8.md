# Rapport du TP 8

Auteur : Mustapha LEKRARI (dépôt individuel, base réalisée en binôme avec Yazid HABBACHI)

> Mesures relevées le 23 décembre 2026 sur macOS, dans le conteneur `tp8-kfp` (KFP 2.18.3).
> Seule la sortie du T3 (pipeline du kit, avant l'ajout de `signaler_refus`) vient d'une vérification faite
> par l'assistant IA Claude, qui a aussi aidé à écrire le code et ce rapport.

## T1 : sortie du pipeline au seuil 0,80

```text
train : 217 avis, test : 73 avis
ngram_max = 1 : F1 macro = 0.8445
ngram_max = 2 : F1 macro = 0.8368
ngram_max = 3 : F1 macro = 0.7693
Meilleur F1 : 0.8445
Modèle promu (F1 = 0.8445)
```

Les mots seuls (`ngram_max = 1`) donnent le meilleur score. Une explication probable est la petite
taille du corpus : les suites de deux ou trois mots y sont trop rares pour aider le modèle.
Le modèle promu est le fichier `local_outputs/<exécution>/promouvoir/champion`.

## T2 : graphe du pipeline

Dépendances lues dans `pipeline.yaml` (`dependentTasks`, `raw`, `condition`), après le T5 :

```mermaid
flowchart TD
    P[preparer] --> E1["entrainer, ngram_max = 1"]
    P --> E2["entrainer, ngram_max = 2"]
    P --> E3["entrainer, ngram_max = 3"]
    P --> E4["entrainer, ngram_max = 4"]
    E1 --> C[choisir]
    E2 --> C
    E3 --> C
    E4 --> C
    C --> D{"F1 >= seuil ?"}
    D -- oui --> M[promouvoir]
    D -- non --> R[signaler_refus]
```

## T3 : sortie au seuil 0,85, et pourquoi ce silence est gênant

```text
train : 217 avis, test : 73 avis
ngram_max = 1 : F1 macro = 0.8445
ngram_max = 2 : F1 macro = 0.8368
ngram_max = 3 : F1 macro = 0.7693
Meilleur F1 : 0.8445
Pipeline 'sentiment-app' finished with status SUCCESS
```

Aucune ligne « Modèle promu », et pourtant le statut est `SUCCESS` : il indique que les étapes prévues
se sont exécutées, pas qu'un modèle a été publié. En production, l'équipe croirait servir le nouveau
modèle alors que l'ancien est toujours en place. Au TP 5, `src/promote.py` rendait un code de retour
non nul, qui arrêtait la chaîne.

## T4 : durées

| Lancement | Durée | Étapes exécutées |
| --- | --- | --- |
| Premier, avec `--cache` | 3,6 s | Toutes |
| Deuxième, rien n'a changé | 0,0 s (moins de 0,05 s) | Aucune : les résultats viennent du cache |
| Troisième, `ngram_max = 4` ajouté | 1,2 s | Le nouvel essai, puis `choisir` et `promouvoir` |

Ces durées, affichées par `lancer.py`, ne comptent pas le démarrage du conteneur. Sans cache, le
pipeline à quatre essais prend 4,1 s (seuil 0,85).

Une étape est réutilisée si son code et ses entrées n'ont pas changé. Ajouter un essai modifie la liste
des scores reçue par `choisir`, qui est donc relancé, ainsi que `promouvoir`. Le quatrième essai donne
0,7564 et ne change pas le modèle retenu.

## T5 : code de `signaler_refus`, sorties à 0,85 et à 0,80

```python
@dsl.component(base_image=IMAGE)
def signaler_refus(f1: float, seuil: float):
    """Rend le refus visible : aucun modèle n'est promu sous le seuil."""
    print(f"Refus : F1 = {f1:.4f}, sous le seuil {seuil:.2f}")

# dans pipeline_sentiment, juste après le bloc dsl.If
    with dsl.Else():
        signaler_refus(f1=choix.outputs["Output"], seuil=seuil)
```

| Seuil | Message de décision |
| --- | --- |
| 0,85 | `Refus : F1 = 0.8445, sous le seuil 0.85` |
| 0,80 | `Modèle promu (F1 = 0.8445)` |

Extrait de la sortie à 0,85 :

```text
Meilleur F1 : 0.8445
Skipping conditional task condition-4 (condition evaluated to False)
Refus : F1 = 0.8445, sous le seuil 0.85
Task 'signaler-refus' finished with status SUCCESS
Pipeline 'sentiment-app' finished with status SUCCESS
Durée : 4.1 s (seuil 0.85, cache inactif)
```

Les deux messages ne s'affichent jamais ensemble : `dsl.Else` compile la condition inverse.
Après recompilation, `pipeline.yaml` contient cinq lignes `image:` et deux lignes `condition:`.

Limite : le pipeline se termine toujours en `SUCCESS` après un refus. Le message le rend visible dans
le journal, mais une vraie alerte demanderait une notification ou un échec volontaire de l'étape.

## Réponses aux questions 1 à 5

À compléter à partir de l'énoncé du TP 8.

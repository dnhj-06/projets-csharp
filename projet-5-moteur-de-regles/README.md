# Projet 5 — Mini-projet : moteur de règles simple pour un cas métier
 
**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications (319)
**Classe :** E1A
**Auteur :** Drilon Nuhija
**Date :** 04.12.2026
**Outils :** C# / .NET 10 (SDK 10.0.403), VS Code, application console
 
---
 
## Contexte
 
Une entreprise veut automatiser des décisions simples à partir de règles métier. J'ai fait un moteur de règles qui calcule la **remise sur une commande** dans le petit commerce des projets 3 et 4. Chaque règle est une classe à part, et le moteur les applique sans savoir lesquelles existent. Une nouvelle règle s'ajoute donc sans modifier le moteur.
 
### Résumé
 
| Élément | Résultat |
|---|---|
| Cas métier | éligibilité à une remise sur une commande |
| Structure | interface `IRegle` + une classe par règle + classe `Moteur` |
| Règles | 5 au départ, 6 après l'ajout de la règle week-end |
| Combinaison | les remises s'additionnent, plafond de 20 % |
| Tests | 13 / 13 ✅ avant l'ajout, 15 / 15 ✅ après |
| Extensibilité | nouvelle règle = 1 nouveau fichier + 1 ligne, moteur pas modifié |
 
---
 
## 1. Définir le cas métier avec le formateur
 
**Cas proposé :** éligibilité à une remise sur une commande (c'est l'exemple du sujet). Je l'ai appliqué au petit commerce des projets précédents.
 
**Données d'entrée** (classe `Commande`) :
 
| Donnée | Type | Exemple |
|---|---|---|
| `Client` | texte | Client test |
| `Montant` | `decimal`, CHF avant remise | 150.00 |
| `NombreArticles` | entier | 12 |
| `CarteFidelite` | oui / non | true |
| `Jour` | jour de la semaine (`DayOfWeek`) | Tuesday |
| `CodePromo` | texte, vide si pas de code | NOEL10 |
 
**Règles métier :**
 
| Règle | Condition | Remise |
|---|---|---|
| Montant minimum | montant ≥ 100 CHF | 5 % |
| Carte de fidélité | le client a la carte | 10 % |
| Nombre d'articles | au moins 10 articles | 3 % |
| Jour de remise | commande un mardi (jour calme) | 2 % |
| Code promo | code `NOEL10` (majuscules ou minuscules) | 10 % |
| Week-end *(ajoutée en section 5)* | samedi ou dimanche | 4 % |
 
**Comment les règles se combinent :** toutes les règles remplies s'additionnent, mais la remise ne dépasse jamais **20 %** (plafond). Sans plafond, un client qui coche toutes les cases aurait 30 % ou plus, ce qui serait trop pour un petit commerce.
 
**Résultat :** la liste des règles appliquées, la remise finale en % et le montant à payer.
 
---
 
## 2. Concevoir une structure de règles (classes, interfaces)
 
| Élément | Rôle |
|---|---|
| `IRegle` (interface) | le « contrat » de toute règle : un `Nom`, un `Pourcentage`, et `EstApplicable(commande)` qui répond oui ou non |
| `RegleMontantMinimum`, `RegleCarteFidelite`, `RegleNombreArticles`, `RegleJour`, `RegleCodePromo` | une classe par règle, dans le dossier `Regles/`, chacune implémente `IRegle` |
| `Moteur` | garde une liste de `IRegle`, les évalue et applique le plafond |
| `Resultat` | ce que renvoie le moteur : règles appliquées, total, remise finale, montant final |
| `Commande` | les données d'entrée |
 
```mermaid
classDiagram
    class IRegle {
        <<interface>>
        +string Nom
        +decimal Pourcentage
        +EstApplicable(Commande) bool
    }
    class RegleMontantMinimum
    class RegleCarteFidelite
    class RegleNombreArticles
    class RegleJour
    class RegleCodePromo
    class RegleWeekend
    class Moteur {
        -List~IRegle~ regles
        +decimal Plafond
        +AjouterRegle(IRegle)
        +Evaluer(Commande) Resultat
    }
    class Commande {
        +decimal Montant
        +int NombreArticles
        +bool CarteFidelite
        +DayOfWeek Jour
        +string CodePromo
    }
    class Resultat {
        +List~IRegle~ ReglesAppliquees
        +decimal TotalRegles
        +decimal RemiseFinale
        +bool Plafonne
        +decimal MontantFinal
    }
    IRegle <|.. RegleMontantMinimum
    IRegle <|.. RegleCarteFidelite
    IRegle <|.. RegleNombreArticles
    IRegle <|.. RegleJour
    IRegle <|.. RegleCodePromo
    IRegle <|.. RegleWeekend
    Moteur o-- IRegle
    Moteur ..> Commande : évalue
    Moteur ..> Resultat : renvoie
```
 
Version texte :
 
```
          IRegle (interface)
          Nom, Pourcentage,
          EstApplicable(commande)
                 ^
   +------+------+------+------+------+
   |      |      |      |      |      |
Montant Carte  Nombre Jour   Code   Week-end
Minimum Fidel. Artic.        Promo  (ajoutée)
 
Moteur
  - regles : liste de IRegle
  + Plafond (20 %)
  + AjouterRegle(regle)
  + Evaluer(commande) -> Resultat
 
Commande --> Moteur --> Resultat
```
 
**Pourquoi cette structure :**
 
- **Une interface plutôt qu'un gros `if / else`.** On aurait pu tout écrire dans une seule méthode (`if (montant >= 100) remise += 5; if (carte) remise += 10; …`). Mais à chaque nouvelle règle, il faudrait modifier cette méthode, avec le risque de casser les autres. Avec `IRegle`, chaque règle est isolée dans sa propre classe, et le moteur ne change jamais.
- **Le moteur ne connaît que `IRegle`.** Il ne sait pas qu'il existe une règle « carte de fidélité » : il demande juste à chaque règle « est-ce que tu t'appliques ? ».
- **Des règles paramétrables.** Le seuil, le jour, le code et le pourcentage sont donnés à la création (`new RegleMontantMinimum(100, 5)`). On peut changer une valeur ou créer une deuxième règle du même type sans toucher au code de la classe.
- **La configuration à un seul endroit.** Toutes les règles sont branchées au début de `Program.cs`, une ligne par règle.
 
![01_configuration_moteur](https://hackmd.io/_uploads/HJqCilex7x.png)

 
---
 
## 3. Implémenter le moteur d'évaluation des règles
 
`Moteur.Evaluer(commande)` fonctionne ainsi :
 
1. Il crée un `Resultat` vide.
2. Pour **chaque** règle de la liste, il appelle `EstApplicable(commande)`. Si la réponse est oui, il ajoute la règle aux règles appliquées et additionne son pourcentage.
3. Si le total dépasse le plafond (20 %), la remise finale = le plafond, et `Plafonne = true`.
4. Il calcule le montant final : `montant × (100 − remise) / 100`, arrondi à 2 décimales.
 
Le moteur affiche aussi le détail d'une commande, pour voir comment il a décidé (commande de T13 : 150 CHF, 12 articles, carte, mardi, code NOEL10) :
 
```
=== Détail : commande de T13 ===
  + Montant d'au moins 100 CHF : 5 %
  + Carte de fidélité : 10 %
  + Au moins 10 articles : 3 %
  + Jour de remise : mardi : 2 %
  + Code promo NOEL10 : 10 %
  Total des règles : 30 %
  Remise appliquée : 20 % (plafond atteint)
  Montant : 150,00 CHF -> 120,00 CHF
```
 
---
 
## 4. Tester avec plusieurs jeux de données
 
Les tests sont dans `Program.cs` : chaque test crée une commande, l'envoie au moteur et compare la remise obtenue avec la remise attendue (`[OK]` ou `[ERREUR]`). Ils couvrent :
 
- **chaque règle seule** (T02, T05 à T08) ;
- **aucune règle** (T01, T10) ;
- **les limites** : 100 CHF pile donne la remise, 99.95 CHF ne la donne pas (T03, T04) ;
- **la casse du code promo** (T09) ;
- **le cumul** de plusieurs règles (T11) ;
- **le plafond** : 20 % pile sans dépassement (T12), et 30 % ramené à 20 % (T13).
 
| N° | Jeu de données | Attendu | Obtenu | Montant final | |
|---|---|---|---|---|---|
| T01 | 50 CHF, 2 articles, lundi, pas de carte ni de code | 0 % | 0 % | 50,00 | ✅ |
| T02 | 150 CHF | 5 % | 5 % | 142,50 | ✅ |
| T03 | 100 CHF pile (limite) | 5 % | 5 % | 95,00 | ✅ |
| T04 | 99.95 CHF (juste sous la limite) | 0 % | 0 % | 99,95 | ✅ |
| T05 | carte de fidélité | 10 % | 10 % | 45,00 | ✅ |
| T06 | 12 articles | 3 % | 3 % | 48,50 | ✅ |
| T07 | commande un mardi | 2 % | 2 % | 49,00 | ✅ |
| T08 | code `NOEL10` | 10 % | 10 % | 45,00 | ✅ |
| T09 | code `noel10` (minuscules) | 10 % | 10 % | 45,00 | ✅ |
| T10 | code faux `PROMO` | 0 % | 0 % | 50,00 | ✅ |
| T11 | carte + 150 CHF + 12 articles (10 + 5 + 3) | 18 % | 18 % | 123,00 | ✅ |
| T12 | carte + code (10 + 10, plafond pile) | 20 % | 20 % | 40,00 | ✅ |
| T13 | tout (5 + 10 + 3 + 2 + 10 = 30 %) | 20 % (plafond) | 20 % | 120,00 | ✅ |
 
**Résultat : 13 / 13 tests réussis.**
 
![02_execution_13_tests](https://hackmd.io/_uploads/ByDJ3leeQx.png)

 
---
 
## 5. Documenter comment ajouter une nouvelle règle facilement
 
### Marche à suivre
 
Pour ajouter une règle, il y a 3 étapes, et **le moteur (`Moteur.cs`) et les autres règles ne changent pas** :
 
| Étape | Où | Quoi |
|---|---|---|
| 1 | nouveau fichier dans `Regles/` | une classe qui implémente `IRegle` : `Nom`, `Pourcentage`, `EstApplicable` |
| 2 | `Program.cs`, partie configuration | une ligne `moteur.AjouterRegle(new MaRegle(...));` |
| 3 | `Program.cs`, partie tests | un ou plusieurs `Tester(...)` pour la nouvelle règle |
 
Si la règle ressemble à une règle existante avec d'autres valeurs (par exemple « 8 % dès 300 CHF »), même pas besoin de nouvelle classe : la ligne `moteur.AjouterRegle(new RegleMontantMinimum(300, 8));` suffit, parce que les règles sont paramétrables.
 
Si la nouvelle règle a besoin d'une donnée qui n'existe pas encore dans `Commande` (par exemple l'âge du client), il faut d'abord ajouter cette propriété dans `Commande`. Les règles existantes ne l'utilisent pas, donc elles ne sont pas touchées.
 
### Exemple réel : la règle « Week-end »
 
Nouvelle règle : **4 % le samedi et le dimanche.** La classe `RegleJour` ne gère qu'un seul jour, il fallait donc une nouvelle classe.
 
**Étape 1 :** nouveau fichier `Regles/RegleWeekend.cs` :
 
```csharp
public class RegleWeekend : IRegle
{
    public string Nom => "Week-end";
    public decimal Pourcentage { get; }
 
    public RegleWeekend(decimal pourcentage)
    {
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.Jour == DayOfWeek.Saturday || commande.Jour == DayOfWeek.Sunday;
    }
}
```
 
![03_nouvelle_regle_weekend](https://hackmd.io/_uploads/SyVlnxllXe.png)

 
**Étape 2 :** une ligne dans `Program.cs` :
 
```csharp
moteur.AjouterRegle(new RegleWeekend(4));
```
 
![04_ligne_ajoutee_program](https://hackmd.io/_uploads/HJkW2lleQl.png)

 
![05_dossier_regles](https://hackmd.io/_uploads/HkHZ3lxe7x.png)

 
**Étape 3 :** deux tests :
 
| N° | Jeu de données | Attendu | Obtenu | Montant final | |
|---|---|---|---|---|---|
| T14 | 50 CHF un samedi | 4 % | 4 % | 48,00 | ✅ |
| T15 | 50 CHF un dimanche + carte (4 + 10) | 14 % | 14 % | 43,00 | ✅ |
 
### Preuve que l'ajout ne casse rien
 
| | Avant l'ajout | Après l'ajout |
|---|---|---|
| Règles chargées | 5 | 6 (`Week-end : 4 %`) |
| Tests T01 à T13 | 13 / 13 ✅ | 13 / 13 ✅, mêmes résultats |
| Nouveaux tests T14, T15 | — | 2 / 2 ✅ |
| Total | 13 / 13 | **15 / 15** |
| Fichiers modifiés | — | `Program.cs` (1 ligne de configuration + 2 tests) |
| Fichier ajouté | — | `Regles/RegleWeekend.cs` |
| `Moteur.cs`, `IRegle.cs`, `Commande.cs`, 5 anciennes règles | — | **pas modifiés** |
 
![06_execution_15_tests](https://hackmd.io/_uploads/rkfzngxeme.png)

 
---
 
## Code source
 
<details>
<summary>IRegle.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Ce que toute règle de remise doit avoir.
// Le moteur ne connaît que cette interface : il ne sait pas quelles règles existent.
// Pour ajouter une règle, il suffit de créer une classe qui implémente IRegle.
public interface IRegle
{
    // nom court affiché dans les résultats
    string Nom { get; }
 
    // remise donnée par la règle, en pourcentage (10 = 10 %)
    decimal Pourcentage { get; }
 
    // true si la commande remplit la condition de la règle
    bool EstApplicable(Commande commande);
}
```
</details>
 
<details>
<summary>Moteur.cs (Moteur + Resultat)</summary>
 
```csharp
namespace MoteurRegles;
 
// Le résultat de l'évaluation d'une commande.
public class Resultat
{
    public List<IRegle> ReglesAppliquees { get; } = new List<IRegle>();
    public decimal TotalRegles { get; set; }    // somme des remises, avant plafond
    public decimal RemiseFinale { get; set; }   // après plafond, en %
    public bool Plafonne { get; set; }
    public decimal MontantFinal { get; set; }   // en CHF
}
 
// Le moteur : il garde une liste de règles et les essaie une par une.
public class Moteur
{
    private List<IRegle> regles = new List<IRegle>();
 
    // remise maximum, même si plusieurs règles s'additionnent
    public decimal Plafond { get; }
 
    public Moteur(decimal plafond)
    {
        Plafond = plafond;
    }
 
    public void AjouterRegle(IRegle regle)
    {
        regles.Add(regle);
    }
 
    public List<IRegle> Regles()
    {
        return regles;
    }
 
    public Resultat Evaluer(Commande commande)
    {
        Resultat resultat = new Resultat();
 
        // on garde toutes les règles qui s'appliquent et on additionne leurs remises
        foreach (IRegle regle in regles)
        {
            if (regle.EstApplicable(commande))
            {
                resultat.ReglesAppliquees.Add(regle);
                resultat.TotalRegles += regle.Pourcentage;
            }
        }
 
        // les remises se cumulent, mais jamais plus que le plafond
        if (resultat.TotalRegles > Plafond)
        {
            resultat.RemiseFinale = Plafond;
            resultat.Plafonne = true;
        }
        else
        {
            resultat.RemiseFinale = resultat.TotalRegles;
        }
 
        decimal montant = commande.Montant * (100 - resultat.RemiseFinale) / 100;
        resultat.MontantFinal = Math.Round(montant, 2);
 
        return resultat;
    }
}
```
</details>
 
<details>
<summary>Commande.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Les données d'entrée : une commande d'un client au magasin.
public class Commande
{
    public string Client { get; set; } = "";
    public decimal Montant { get; set; }        // total en CHF, avant remise
    public int NombreArticles { get; set; }
    public bool CarteFidelite { get; set; }
    public DayOfWeek Jour { get; set; }         // jour de la commande
    public string CodePromo { get; set; } = ""; // vide = pas de code
}
```
</details>
 
<details>
<summary>Regles/RegleMontantMinimum.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Remise si le montant de la commande atteint un seuil.
public class RegleMontantMinimum : IRegle
{
    private decimal seuil;
 
    public string Nom => $"Montant d'au moins {seuil} CHF";
    public decimal Pourcentage { get; }
 
    // le seuil et le pourcentage sont choisis à la création :
    // on peut faire plusieurs règles de ce type avec des valeurs différentes
    public RegleMontantMinimum(decimal seuil, decimal pourcentage)
    {
        this.seuil = seuil;
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.Montant >= seuil;
    }
}
```
</details>
 
<details>
<summary>Regles/RegleCarteFidelite.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Remise pour les clients qui ont la carte de fidélité.
public class RegleCarteFidelite : IRegle
{
    public string Nom => "Carte de fidélité";
    public decimal Pourcentage { get; }
 
    public RegleCarteFidelite(decimal pourcentage)
    {
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.CarteFidelite;
    }
}
```
</details>
 
<details>
<summary>Regles/RegleNombreArticles.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Remise quand on achète beaucoup d'articles.
public class RegleNombreArticles : IRegle
{
    private int minimum;
 
    public string Nom => $"Au moins {minimum} articles";
    public decimal Pourcentage { get; }
 
    public RegleNombreArticles(int minimum, decimal pourcentage)
    {
        this.minimum = minimum;
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.NombreArticles >= minimum;
    }
}
```
</details>
 
<details>
<summary>Regles/RegleJour.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Remise un jour précis de la semaine (par exemple le mardi, jour calme).
public class RegleJour : IRegle
{
    private DayOfWeek jour;
 
    public string Nom => "Jour de remise : " + NomDuJour(jour);
    public decimal Pourcentage { get; }
 
    public RegleJour(DayOfWeek jour, decimal pourcentage)
    {
        this.jour = jour;
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.Jour == jour;
    }
 
    private static string NomDuJour(DayOfWeek j)
    {
        string[] noms = { "dimanche", "lundi", "mardi", "mercredi", "jeudi", "vendredi", "samedi" };
        return noms[(int)j];
    }
}
```
</details>
 
<details>
<summary>Regles/RegleCodePromo.cs</summary>
 
```csharp
namespace MoteurRegles;
 
// Remise si le client donne le bon code promo.
public class RegleCodePromo : IRegle
{
    private string code;
 
    public string Nom => "Code promo " + code;
    public decimal Pourcentage { get; }
 
    public RegleCodePromo(string code, decimal pourcentage)
    {
        this.code = code;
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        // majuscules / minuscules ignorées : "noel10" marche aussi
        return commande.CodePromo.Trim().ToUpper() == code.ToUpper();
    }
}
```
</details>
 
<details>
<summary>Regles/RegleWeekend.cs (ajoutée en section 5)</summary>
 
```csharp
namespace MoteurRegles;
 
// Nouvelle règle : remise le samedi et le dimanche.
public class RegleWeekend : IRegle
{
    public string Nom => "Week-end";
    public decimal Pourcentage { get; }
 
    public RegleWeekend(decimal pourcentage)
    {
        Pourcentage = pourcentage;
    }
 
    public bool EstApplicable(Commande commande)
    {
        return commande.Jour == DayOfWeek.Saturday || commande.Jour == DayOfWeek.Sunday;
    }
}
```
</details>
 
<details>
<summary>Program.cs (configuration + tests)</summary>
 
```csharp
using MoteurRegles;
 
Console.OutputEncoding = System.Text.Encoding.UTF8;
 
// 1. Configuration : on crée le moteur et on lui donne les règles.
// Pour ajouter une règle, il suffit d'ajouter une ligne ici.
Moteur moteur = new Moteur(20); // remise maximum : 20 %
 
moteur.AjouterRegle(new RegleMontantMinimum(100, 5));
moteur.AjouterRegle(new RegleCarteFidelite(10));
moteur.AjouterRegle(new RegleNombreArticles(10, 3));
moteur.AjouterRegle(new RegleJour(DayOfWeek.Tuesday, 2));
moteur.AjouterRegle(new RegleCodePromo("NOEL10", 10));
moteur.AjouterRegle(new RegleWeekend(4));
 
Console.WriteLine("=== Règles chargées ===");
foreach (IRegle r in moteur.Regles())
    Console.WriteLine($"- {r.Nom} : {r.Pourcentage} %");
Console.WriteLine($"Plafond : {moteur.Plafond} %");
 
// 2. Jeux de tests : une commande + la remise attendue
Console.WriteLine();
Console.WriteLine("=== Tests ===");
 
int reussis = 0;
int total = 0;
 
Tester("T01 Aucune règle", Cmd(50, 2, false, DayOfWeek.Monday, ""), 0);
Tester("T02 Montant 150 CHF", Cmd(150, 2, false, DayOfWeek.Monday, ""), 5);
Tester("T03 Montant 100 CHF pile", Cmd(100, 2, false, DayOfWeek.Monday, ""), 5);
Tester("T04 Montant 99.95 CHF", Cmd(99.95m, 2, false, DayOfWeek.Monday, ""), 0);
Tester("T05 Carte de fidélité", Cmd(50, 2, true, DayOfWeek.Monday, ""), 10);
Tester("T06 12 articles", Cmd(50, 12, false, DayOfWeek.Monday, ""), 3);
Tester("T07 Commande un mardi", Cmd(50, 2, false, DayOfWeek.Tuesday, ""), 2);
Tester("T08 Code NOEL10", Cmd(50, 2, false, DayOfWeek.Monday, "NOEL10"), 10);
Tester("T09 Code en minuscules", Cmd(50, 2, false, DayOfWeek.Monday, "noel10"), 10);
Tester("T10 Code faux", Cmd(50, 2, false, DayOfWeek.Monday, "PROMO"), 0);
Tester("T11 Carte + montant + articles", Cmd(150, 12, true, DayOfWeek.Monday, ""), 18);
Tester("T12 Carte + code = 20 pile", Cmd(50, 2, true, DayOfWeek.Monday, "NOEL10"), 20);
Tester("T13 Tout (30 %) -> plafond", Cmd(150, 12, true, DayOfWeek.Tuesday, "NOEL10"), 20);
Tester("T14 Commande un samedi", Cmd(50, 2, false, DayOfWeek.Saturday, ""), 4);
Tester("T15 Dimanche + carte", Cmd(50, 2, true, DayOfWeek.Sunday, ""), 14);
 
Console.WriteLine();
Console.WriteLine($"Résultat : {reussis} / {total} tests réussis");
 
// 3. Détail d'une commande, pour voir comment le moteur décide
Console.WriteLine();
Console.WriteLine("=== Détail : commande de T13 ===");
Commande exemple = Cmd(150, 12, true, DayOfWeek.Tuesday, "NOEL10");
Resultat res = moteur.Evaluer(exemple);
foreach (IRegle r in res.ReglesAppliquees)
    Console.WriteLine($"  + {r.Nom} : {r.Pourcentage} %");
Console.WriteLine($"  Total des règles : {res.TotalRegles} %");
Console.WriteLine($"  Remise appliquée : {res.RemiseFinale} %" + (res.Plafonne ? " (plafond atteint)" : ""));
Console.WriteLine($"  Montant : {exemple.Montant:F2} CHF -> {res.MontantFinal:F2} CHF");
 
 
// lance un test et affiche une ligne OK / ERREUR
void Tester(string nom, Commande commande, decimal attendu)
{
    Resultat r = moteur.Evaluer(commande);
    bool ok = r.RemiseFinale == attendu;
 
    total++;
    if (ok)
        reussis++;
 
    string etat = ok ? "[OK]    " : "[ERREUR]";
    Console.WriteLine($"{etat} {nom,-32} attendu {attendu,2} %  obtenu {r.RemiseFinale,2} %  -> {r.MontantFinal,7:F2} CHF");
}
 
// raccourci pour créer une commande de test
static Commande Cmd(decimal montant, int articles, bool carte, DayOfWeek jour, string code)
{
    Commande c = new Commande();
    c.Client = "Client test";
    c.Montant = montant;
    c.NombreArticles = articles;
    c.CarteFidelite = carte;
    c.Jour = jour;
    c.CodePromo = code;
    return c;
}
```
</details>
 
---
 
## Incidents rencontrés
 
> **Incident 1 — Erreur CS0165 après l'ajout des tests T14 et T15**
> **Constat :** après l'ajout de la règle week-end, `dotnet run` ne compile plus : `Program.cs(14,1): error CS0165: Utilisation d'une variable locale non assignée 'reussis'` (et pareil pour `total`).
> **Cause :** j'avais collé les deux lignes `Tester("T14…")` et `Tester("T15…")` en haut du fichier (lignes 14 et 15), avant `int reussis = 0;` et `int total = 0;`. La fonction `Tester` utilise ces deux compteurs, qui n'avaient pas encore de valeur à ce moment-là.
> **Résolution :** j'ai déplacé les deux tests sous `T13`, après la création des compteurs. Ensuite, 15 / 15 tests réussis (capture 06).
 
![07_incident_tests_mal_places](https://hackmd.io/_uploads/HkAf3gxemg.png)

 
![08_incident_erreur_cs0165](https://hackmd.io/_uploads/BJEXnleeme.png)

 
| N° | Problème | Cause | Résolution | État |
|---|---|---|---|---|
| 1 | `CS0165` variable locale non assignée | tests appelés avant `int reussis = 0;` et `int total = 0;` | tests déplacés sous T13 | ✅ |
 
Cet incident ne vient pas du moteur : c'était une erreur de placement dans `Program.cs`. Il montre quand même qu'il faut ajouter les tests au bon endroit (étape 3 de la marche à suivre).
 
---
 
## Limites
 
- Les remises s'additionnent toujours. Il n'y a pas de règle « non cumulable » (par exemple : un code promo qui ne se cumule pas avec la carte) ni de priorité entre règles. Il faudrait ajouter une propriété comme `Cumulable` dans `IRegle`.
- Les règles sont configurées dans le code (`Program.cs`). Pour qu'un gérant puisse les changer sans programmer, il faudrait les lire depuis un fichier (CSV ou JSON, comme au projet 3).
- Seules des remises en % sont possibles, pas de montant fixe (par exemple 5 CHF offerts).
- Le montant final est arrondi au centime, pas aux 5 centimes comme en caisse en Suisse.
 
---
 
## Livrables
 
| Livrable | Où | État |
|---|---|---|
| Code source du moteur de règles | section « Code source » (`IRegle`, `Moteur`, `Commande`, 6 règles, `Program`) | ✅ |
| Jeu de tests couvrant plusieurs cas | section 4 (T01 à T13) et section 5 (T14, T15) : 15 / 15 ✅ | ✅ |
| Documentation d'extensibilité | section 5 : marche à suivre, exemple réel (règle week-end), preuve avant / après | ✅ |
 

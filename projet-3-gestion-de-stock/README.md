# Projet 3 — Petite application de gestion de stock avec fichiers
 
**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications (319)
**Classe :** E1A
**Auteur :** Drilon Nuhija
**Date :** 02.12.2026
**Outils :** C# / .NET 10 (SDK 10.0.403), VS Code, application console
 
---
 
## Contexte
 
Un petit commerce veut suivre son stock avec une application C#. Les données doivent être gardées dans un fichier, pour qu'on les retrouve quand on relance le programme. J'ai fait une application console qui gère des produits (ajout, entrée, retrait, modification, suppression) et qui sauvegarde tout dans un fichier CSV.
 
### Résumé
 
| Élément | Résultat |
|---|---|
| Classes | `Produit`, `Stock` + `Program` (menu) |
| Opérations | ajouter, afficher, entrée de stock, retrait, modifier le prix, supprimer |
| Fichier | `stock.csv` (CSV, séparateur `;`) |
| Sauvegarde | automatique après chaque modification |
| Chargement | au démarrage, avec gestion du fichier absent et des lignes incorrectes |
| Persistance | stock identique avant et après redémarrage ✅ |
| Tests | 17 tests, 17 ✅ (dont 1 après correction, voir Incidents) |
 
---
 
## 1. Modéliser la classe Produit et le stock
 
| Classe | Rôle | Contenu |
|---|---|---|
| `Produit` | un article du magasin | `Id`, `Nom`, `Prix` (`decimal`), `Quantite` |
| `Stock` | la liste des produits, les opérations et le fichier | liste `produits`, `prochainId`, `cheminFichier` |
| `Program` | le menu | lit les choix de l'utilisateur et appelle `Stock` |
 
Pourquoi ces choix :
 
- **`decimal` pour le prix** et pas `double` : `decimal` garde exactement les centimes (2.10 reste 2.10), alors qu'un `double` peut donner 2.0999999…
- **Un `Id` pour chaque produit** : c'est avec ce numéro qu'on choisit le produit dans le menu. Il est donné automatiquement avec un compteur (`prochainId`).
- **Toutes les règles et le fichier sont dans `Stock`** : `Program` ne fait que le menu. Comme dans le projet 1, les méthodes renvoient `true` ou `false` avec un message, et le programme ne plante pas en cas d'erreur.
### Diagramme de classes
 
```mermaid
classDiagram
    class Produit {
        +int Id
        +string Nom
        +decimal Prix
        +int Quantite
    }
    class Stock {
        -List~Produit~ produits
        -int prochainId
        -string cheminFichier
        +Ajouter()
        +Lister()
        +Trouver()
        +Entree()
        +Retrait()
        +ModifierPrix()
        +Supprimer()
        +Sauvegarder()
        +Charger()
    }
    Stock "1" o-- "*" Produit
    Stock ..> stock_csv : lit / écrit
```
 
Version texte :
 
```
Stock
  - produits      : liste de Produit
  - prochainId    : int
  - cheminFichier : "stock.csv"
  + Ajouter(), Lister(), Trouver()
  + Entree(), Retrait()
  + ModifierPrix(), Supprimer()
  + Sauvegarder(), Charger()
 
Produit : Id, Nom, Prix, Quantite
 
Stock 1 --- * Produit
Stock ---> stock.csv (lit au démarrage,
           écrit après chaque modif)
```
 
---
 
## 2. Implémenter les opérations CRUD de base
 
| CRUD | Méthode | Menu | Erreurs refusées |
|---|---|---|---|
| **C**reate | `Ajouter` | 1. Ajouter un produit | nom vide, nom avec `;`, prix ou quantité négatifs |
| **R**ead | `Lister`, `Trouver` | 2. Afficher le stock | stock vide → `Le stock est vide.` |
| **U**pdate | `Entree` | 3. Entrée de stock | produit inconnu, quantité ≤ 0 |
| **U**pdate | `Retrait` | 4. Retrait de stock | produit inconnu, quantité ≤ 0, **plus que le stock** |
| **U**pdate | `ModifierPrix` | 5. Modifier un prix | produit inconnu, prix négatif |
| **D**elete | `Supprimer` | 6. Supprimer un produit | produit inconnu |
 
Pour le prix, le programme accepte un point ou une virgule (`LirePrix` remplace `,` par `.`). Dans mes tests, j'ai toujours tapé un point.
 
### Premier lancement : ajout des produits
 
![01_premier_lancement_sans_fichier](https://hackmd.io/_uploads/HkMwDupJ7x.png)

 
![02_ajouts_coca_chips](https://hackmd.io/_uploads/S12wv_pkme.png)

 
En ajoutant le chewing-gum, j'ai oublié de taper `1` avant le nom. Le nom, le prix et la quantité ont donc été lus comme des choix de menu. Le programme a répondu 3 fois `Choix invalide.` sans planter, puis j'ai ajouté le briquet (numéro 3) et le chewing-gum (numéro 4).
 
![03_saisie_hors_menu_briquet](https://hackmd.io/_uploads/BkqOwuaJQl.png)

 
![04_ajout_chewing_gum](https://hackmd.io/_uploads/rJ_cwupJme.png)

 
![05_stock_4_produits](https://hackmd.io/_uploads/Bykowd6yQg.png)

 
### Modifications et cas d'erreur
 
![06_entree_coca](https://hackmd.io/_uploads/BJuivO617x.png)

 
![07_retrait_chips](https://hackmd.io/_uploads/rJg2Pua17x.png)

 
![08_erreur_stock_insuffisant](https://hackmd.io/_uploads/SJS3v_pkme.png)

 
![09_erreur_prix_negatif](https://hackmd.io/_uploads/SJchP_TyXl.png)

 
![10_modif_prix_chewing_gum](https://hackmd.io/_uploads/SJzTD_T1mx.png)

 
![11_erreur_produit_inconnu](https://hackmd.io/_uploads/S1O6wO6k7l.png)

 
![12_suppression_briquet](https://hackmd.io/_uploads/B1kCDOp1ml.png)

 
![13_stock_avant_fermeture](https://hackmd.io/_uploads/H1PAPuayQg.png)

 
![14_quitter](https://hackmd.io/_uploads/r1Zy_upkXx.png)

 
---
 
## 3. Implémenter la sauvegarde dans un fichier
 
J'ai choisi un fichier **CSV** (texte avec des colonnes séparées par `;`) :
 
- on peut l'ouvrir et le lire directement (VS Code, Bloc-notes, Excel)
- il est simple à écrire et à relire en C# avec `File.WriteAllLines`, `File.ReadAllLines` et `Split(';')`
- pour un petit stock, pas besoin de JSON ou d'une base de données
**Quand le fichier est écrit :** après **chaque** modification (ajout, entrée, retrait, prix, suppression), `Sauvegarder()` réécrit tout le fichier. Si le programme est fermé sans passer par « Quitter » (fenêtre fermée, plantage), rien n'est perdu.
 
### Format du fichier `stock.csv`
 
| Élément | Règle |
|---|---|
| Nom et emplacement | `stock.csv`, dans le dossier où le programme est lancé |
| Encodage | texte UTF-8 (les accents passent) |
| Ligne 1 | en-tête fixe : `Id;Nom;Prix;Quantite` |
| Lignes suivantes | un produit par ligne |
| Séparateur | point-virgule `;` |
| Lignes vides | ignorées au chargement |
 
| Colonne | Type | Exemple | Règle |
|---|---|---|---|
| `Id` | nombre entier | `4` | unique, donné par le programme |
| `Nom` | texte | `Chewing-gum menthe` | pas vide, sans `;` (sinon les colonnes seraient décalées) |
| `Prix` | nombre décimal | `2.10` | toujours avec un **point** et 2 décimales, en CHF |
| `Quantite` | nombre entier | `40` | 0 ou plus |
 
À l'écran, le prix est affiché avec une virgule (`2,10 CHF`), parce que Windows est en français. Dans le fichier, il est toujours écrit avec un point grâce à `CultureInfo.InvariantCulture`. Sinon, le même fichier pourrait être écrit `2,10` sur un PC et `2.10` sur un autre, et ne plus se relire correctement.
 
Contenu du fichier après le premier lancement :
 
```
Id;Nom;Prix;Quantite
1;Coca-Cola;2.50;36
2;Chips paprika;3.20;10
4;Chewing-gum menthe;2.10;40
```
 
![15_fichier_stock_csv](https://hackmd.io/_uploads/BJIgdOaymx.png)

 
---
 
## 4. Implémenter le chargement du fichier au démarrage
 
Au démarrage, `Program` appelle `stock.Charger()` avant d'afficher le menu :
 
| Cas | Ce que fait le programme | Message |
|---|---|---|
| Le fichier n'existe pas | démarre avec un stock vide | `Pas de fichier stock.csv, on commence avec un stock vide.` |
| Fichier correct | crée un `Produit` par ligne | `3 produit(s) chargé(s) depuis stock.csv.` |
| Ligne vide | la saute | rien |
| Ligne incorrecte (pas 4 colonnes, nombre illisible) | l'ignore et continue | `Ligne 7 ignorée (format incorrect) : …` |
 
Après le chargement, `prochainId` est mis au plus grand `Id` du fichier + 1. Sans ça, le compteur repartirait à 1 à chaque lancement, et on aurait deux produits avec le même numéro.
 
Pour lire les nombres, j'utilise `int.TryParse` et `decimal.TryParse` : une ligne mal écrite ne fait pas planter le programme, elle est juste ignorée.
 
---
 
## 5. Tester la persistance après redémarrage du programme
 
### Preuve de persistance (avant / après redémarrage)
 
| Produit | Avant fermeture (capture 13) | Fichier (capture 15) | Après redémarrage (capture 17) | |
|---|---|---|---|---|
| [1] Coca-Cola | 2,50 CHF, 36 | `1;Coca-Cola;2.50;36` | 2,50 CHF, 36 | ✅ |
| [2] Chips paprika | 3,20 CHF, 10 | `2;Chips paprika;3.20;10` | 3,20 CHF, 10 | ✅ |
| [3] Briquet | supprimé | absent | absent | ✅ |
| [4] Chewing-gum menthe | 2,10 CHF, 40 | `4;Chewing-gum menthe;2.10;40` | 2,10 CHF, 40 | ✅ |
 
Toutes les modifications du premier lancement sont retrouvées après le redémarrage : l'entrée de Coca (36), le retrait de chips (10), le nouveau prix du chewing-gum (2,10) et la suppression du briquet.
 
![16_redemarrage_chargement](https://hackmd.io/_uploads/SJHWdu6yXg.png)

 
![17_apres_redemarrage_fichier_et_stock](https://hackmd.io/_uploads/SksZ_uTJmg.png)

 
Ensuite, j'ai ajouté un produit pour vérifier la numérotation après le chargement. Le journal reçoit le **numéro 5** : le compteur repart bien après le plus grand numéro du fichier (4), et pas à 1.
 
![18_ajout_journal_numero_5](https://hackmd.io/_uploads/B1zf__pkQx.png)

 
![19_stock_avec_journal](https://hackmd.io/_uploads/BJDMud61Xl.png)

 
Pour le dernier test, j'ai ajouté à la main une ligne fausse à la fin du fichier (`abc;Ligne cassée;x;y`), puis j'ai relancé le programme. Ce test a montré un petit défaut, corrigé ensuite (voir Incident 1).
 
![20_fichier_abime_avant_correction](https://hackmd.io/_uploads/Sy6M_uTJQx.png)

 
![21_code_corrige](https://hackmd.io/_uploads/B1Nmudp1ml.png)

 
![22_fichier_abime_apres_correction](https://hackmd.io/_uploads/BJRmd_6k7x.png)

 
### Tableau des tests
 
| N° | Test | Attendu | Obtenu | Capture | |
|---|---|---|---|---|---|
| T01 | Lancement sans fichier | stock vide, pas de plantage | `Pas de fichier stock.csv, on commence avec un stock vide.` | 01 | ✅ |
| T02 | Ajouter 4 produits (prix `2.50` et `2`) | numéros 1 à 4 | `Produit ajouté avec le numéro 1` … `4` | 02, 03, 04 | ✅ |
| T03 | Texte tapé au lieu d'un choix de menu | refusé, pas de plantage | `Choix invalide.` × 3 | 03 | ✅ |
| T04 | Afficher le stock | 4 produits | 4 produits avec prix et quantités | 05 | ✅ |
| T05 | Entrée de 12 Coca-Cola | 24 → 36 | `Coca-Cola : +12, nouveau stock : 36.` | 06 | ✅ |
| T06 | Retrait de 5 chips | 15 → 10 | `Chips paprika : -5, nouveau stock : 10.` | 07 | ✅ |
| T07 | Retrait de 50 chips | refusé | `Erreur : stock insuffisant pour Chips paprika (il en reste 10).` | 08 | ✅ |
| T08 | Ajouter un produit à -3 CHF | refusé | `Erreur : le prix et la quantité ne peuvent pas être négatifs.` | 09 | ✅ |
| T09 | Modifier le prix du chewing-gum | 1,90 → 2,10 | `Nouveau prix de Chewing-gum menthe : 2,10 CHF.` | 10 | ✅ |
| T10 | Retrait sur le produit 9 | refusé | `Erreur : aucun produit avec le numéro 9.` | 11 | ✅ |
| T11 | Supprimer le briquet | supprimé | `Briquet supprimé.` | 12, 13 | ✅ |
| T12 | Contenu du fichier | 3 produits, prix avec un point | voir section 3 | 15 | ✅ |
| T13 | Redémarrage | 3 produits chargés | `3 produit(s) chargé(s) depuis stock.csv.` | 16 | ✅ |
| T14 | Stock après redémarrage | identique à avant | identique (tableau ci-dessus) | 17 | ✅ |
| T15 | Ajout après redémarrage | numéro 5 | `Produit ajouté avec le numéro 5.` | 18, 19 | ✅ |
| T16 | Ligne fausse dans le fichier (avant correction) | seule la ligne fausse ignorée | la ligne vide est aussi signalée | 20 | ❌ |
| T17 | Même test après correction | seule la ligne fausse ignorée | `Ligne 7 ignorée …` / `4 produit(s) chargé(s) … 1 ligne(s) ignorée(s).` | 22 | ✅ |
 
---
 
## Code source
 
Le projet contient 3 fichiers : `Produit.cs`, `Stock.cs` (opérations + fichier) et `Program.cs` (menu).
 
<details>
<summary>Produit.cs</summary>
```csharp
namespace GestionStock;
 
public class Produit
{
    public int Id { get; }
    public string Nom { get; set; }
    public decimal Prix { get; set; }
    public int Quantite { get; set; }
 
    public Produit(int id, string nom, decimal prix, int quantite)
    {
        Id = id;
        Nom = nom;
        Prix = prix;
        Quantite = quantite;
    }
 
    public override string ToString()
    {
        return $"[{Id}] {Nom,-20} {Prix,8:F2} CHF   quantité : {Quantite}";
    }
}
```
</details>
<details>
<summary>Stock.cs</summary>
```csharp
using System.Globalization;
 
namespace GestionStock;
 
// Contient la liste des produits, les opérations (ajout, retrait, modification...)
// et la lecture / écriture du fichier.
// Comme dans le projet 1, les méthodes renvoient false si l'opération est refusée.
public class Stock
{
    private List<Produit> produits = new List<Produit>();
    private int prochainId = 1;
    private string cheminFichier;
 
    public Stock(string cheminFichier)
    {
        this.cheminFichier = cheminFichier;
    }
 
    // CRUD
 
    // Create
    public bool Ajouter(string nom, decimal prix, int quantite, out string message)
    {
        nom = nom.Trim();
        if (nom == "")
        {
            message = "Erreur : le nom est obligatoire.";
            return false;
        }
        // le ; sert de séparateur dans le fichier, il ne doit pas être dans le nom
        if (nom.Contains(';'))
        {
            message = "Erreur : le nom ne doit pas contenir de ;";
            return false;
        }
        if (prix < 0 || quantite < 0)
        {
            message = "Erreur : le prix et la quantité ne peuvent pas être négatifs.";
            return false;
        }
 
        Produit p = new Produit(prochainId, nom, prix, quantite);
        produits.Add(p);
        prochainId++;
        Sauvegarder();
 
        message = "Produit ajouté avec le numéro " + p.Id + ".";
        return true;
    }
 
    // Read
    public List<Produit> Lister()
    {
        return produits;
    }
 
    public Produit? Trouver(int id)
    {
        foreach (Produit p in produits)
        {
            if (p.Id == id)
                return p;
        }
        return null;
    }
 
    // Update : entrée de marchandise
    public bool Entree(int id, int quantite, out string message)
    {
        Produit? p = Trouver(id);
        if (p == null)
        {
            message = "Erreur : aucun produit avec le numéro " + id + ".";
            return false;
        }
        if (quantite <= 0)
        {
            message = "Erreur : la quantité doit être plus grande que 0.";
            return false;
        }
 
        p.Quantite += quantite;
        Sauvegarder();
        message = $"{p.Nom} : +{quantite}, nouveau stock : {p.Quantite}.";
        return true;
    }
 
    // Update : retrait (vente)
    public bool Retrait(int id, int quantite, out string message)
    {
        Produit? p = Trouver(id);
        if (p == null)
        {
            message = "Erreur : aucun produit avec le numéro " + id + ".";
            return false;
        }
        if (quantite <= 0)
        {
            message = "Erreur : la quantité doit être plus grande que 0.";
            return false;
        }
        if (quantite > p.Quantite)
        {
            message = $"Erreur : stock insuffisant pour {p.Nom} (il en reste {p.Quantite}).";
            return false;
        }
 
        p.Quantite -= quantite;
        Sauvegarder();
        message = $"{p.Nom} : -{quantite}, nouveau stock : {p.Quantite}.";
        return true;
    }
 
    // Update : changer le prix
    public bool ModifierPrix(int id, decimal nouveauPrix, out string message)
    {
        Produit? p = Trouver(id);
        if (p == null)
        {
            message = "Erreur : aucun produit avec le numéro " + id + ".";
            return false;
        }
        if (nouveauPrix < 0)
        {
            message = "Erreur : le prix ne peut pas être négatif.";
            return false;
        }
 
        p.Prix = nouveauPrix;
        Sauvegarder();
        message = $"Nouveau prix de {p.Nom} : {nouveauPrix:F2} CHF.";
        return true;
    }
 
    // Delete
    public bool Supprimer(int id, out string message)
    {
        Produit? p = Trouver(id);
        if (p == null)
        {
            message = "Erreur : aucun produit avec le numéro " + id + ".";
            return false;
        }
 
        produits.Remove(p);
        Sauvegarder();
        message = p.Nom + " supprimé.";
        return true;
    }
 
    // Fichier
 
    // Écrit tout le stock dans le fichier CSV.
    // Appelée après chaque modification, comme ça rien n'est perdu
    // même si le programme est fermé sans passer par "Quitter".
    public void Sauvegarder()
    {
        List<string> lignes = new List<string>();
        lignes.Add("Id;Nom;Prix;Quantite");
 
        foreach (Produit p in produits)
        {
            // InvariantCulture : le prix est toujours écrit avec un point (2.50),
            // peu importe la langue de Windows
            string prix = p.Prix.ToString("0.00", CultureInfo.InvariantCulture);
            lignes.Add(p.Id + ";" + p.Nom + ";" + prix + ";" + p.Quantite);
        }
 
        File.WriteAllLines(cheminFichier, lignes);
    }
 
    // Lit le fichier au démarrage. Renvoie un message pour l'utilisateur.
    public string Charger()
    {
        if (!File.Exists(cheminFichier))
            return $"Pas de fichier {cheminFichier}, on commence avec un stock vide.";
 
        string[] lignes = File.ReadAllLines(cheminFichier);
        int ignorees = 0;
 
        // on commence à 1 pour sauter la ligne d'en-tête
        for (int i = 1; i < lignes.Length; i++)
        {
            // une ligne vide n'est pas une erreur, on la saute
            if (lignes[i].Trim() == "")
                continue;
            string[] champs = lignes[i].Split(';');
 
            if (champs.Length != 4
                || !int.TryParse(champs[0], out int id)
                || !decimal.TryParse(champs[2], NumberStyles.Number, CultureInfo.InvariantCulture, out decimal prix)
                || !int.TryParse(champs[3], out int quantite))
            {
                ignorees++;
                Console.WriteLine($"Ligne {i + 1} ignorée (format incorrect) : {lignes[i]}");
                continue;
            }
 
            produits.Add(new Produit(id, champs[1], prix, quantite));
 
            // le prochain numéro doit être plus grand que tous ceux du fichier
            if (id >= prochainId)
                prochainId = id + 1;
        }
 
        string resultat = $"{produits.Count} produit(s) chargé(s) depuis {cheminFichier}.";
        if (ignorees > 0)
            resultat += $" {ignorees} ligne(s) ignorée(s).";
        return resultat;
    }
}
```
</details>
<details>
<summary>Program.cs</summary>
```csharp
using System.Globalization;
using GestionStock;
 
Console.OutputEncoding = System.Text.Encoding.UTF8;
 
// le fichier est créé dans le dossier où on lance le programme
Stock stock = new Stock("stock.csv");
 
Console.WriteLine("=== GESTION DE STOCK ===");
Console.WriteLine(stock.Charger());
 
string message;
bool quitter = false;
 
while (!quitter)
{
    Console.WriteLine();
    Console.WriteLine("1. Ajouter un produit");
    Console.WriteLine("2. Afficher le stock");
    Console.WriteLine("3. Entrée de stock");
    Console.WriteLine("4. Retrait de stock");
    Console.WriteLine("5. Modifier un prix");
    Console.WriteLine("6. Supprimer un produit");
    Console.WriteLine("0. Quitter");
    Console.Write("Votre choix : ");
    string choix = Console.ReadLine() ?? "";
    Console.WriteLine();
 
    switch (choix)
    {
        case "1":
            Console.Write("Nom : ");
            string nom = Console.ReadLine() ?? "";
            decimal prix = LirePrix("Prix (CHF) : ");
            int quantite = LireNombre("Quantité : ");
            stock.Ajouter(nom, prix, quantite, out message);
            Console.WriteLine(message);
            break;
 
        case "2":
            if (stock.Lister().Count == 0)
                Console.WriteLine("Le stock est vide.");
            foreach (Produit p in stock.Lister())
                Console.WriteLine(p);
            break;
 
        case "3":
            int idEntree = LireNombre("Numéro du produit : ");
            int qEntree = LireNombre("Quantité reçue : ");
            stock.Entree(idEntree, qEntree, out message);
            Console.WriteLine(message);
            break;
 
        case "4":
            int idRetrait = LireNombre("Numéro du produit : ");
            int qRetrait = LireNombre("Quantité retirée : ");
            stock.Retrait(idRetrait, qRetrait, out message);
            Console.WriteLine(message);
            break;
 
        case "5":
            int idPrix = LireNombre("Numéro du produit : ");
            decimal nouveauPrix = LirePrix("Nouveau prix (CHF) : ");
            stock.ModifierPrix(idPrix, nouveauPrix, out message);
            Console.WriteLine(message);
            break;
 
        case "6":
            int idSupp = LireNombre("Numéro du produit : ");
            stock.Supprimer(idSupp, out message);
            Console.WriteLine(message);
            break;
 
        case "0":
            quitter = true;
            Console.WriteLine("Au revoir.");
            break;
 
        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}
 
static int LireNombre(string question)
{
    int nombre;
    Console.Write(question);
    while (!int.TryParse(Console.ReadLine(), out nombre))
    {
        Console.WriteLine("Il faut taper un nombre entier.");
        Console.Write(question);
    }
    return nombre;
}
 
// accepte 2.50 et 2,50
static decimal LirePrix(string question)
{
    decimal prix;
    Console.Write(question);
    string saisie = (Console.ReadLine() ?? "").Replace(',', '.');
    while (!decimal.TryParse(saisie, NumberStyles.Number, CultureInfo.InvariantCulture, out prix))
    {
        Console.WriteLine("Il faut taper un prix, par exemple 2.50");
        Console.Write(question);
        saisie = (Console.ReadLine() ?? "").Replace(',', '.');
    }
    return prix;
}
```
</details>
---
 
## Incidents rencontrés
 
> **Incident 1 — Une ligne vide du fichier est signalée comme incorrecte**
> **Constat :** après avoir ajouté la ligne `abc;Ligne cassée;x;y` à la fin de `stock.csv`, le chargement affiche deux erreurs au lieu d'une : `Ligne 6 ignorée (format incorrect) :` (une ligne vide) et `Ligne 7 ignorée (format incorrect) : abc;Ligne cassée;x;y`, puis `2 ligne(s) ignorée(s)`. Le programme ne plante pas, et les 4 produits sont bien chargés.
> **Cause :** il restait une ligne vide entre le dernier produit et la ligne ajoutée. Dans `Charger()`, toutes les lignes passaient dans `Split(';')`, et une ligne vide n'a pas 4 colonnes, donc elle était comptée comme une erreur.
> **Résolution :** dans la boucle de `Charger()`, avant le `Split`, j'ai ajouté `if (lignes[i].Trim() == "") continue;` pour sauter les lignes vides. Après relance, seule la ligne 7 est signalée : `4 produit(s) chargé(s) depuis stock.csv. 1 ligne(s) ignorée(s).` (capture 22).
 
| N° | Problème | Cause | Résolution | État |
|---|---|---|---|---|
| 1 | ligne vide signalée comme incorrecte | les lignes vides n'étaient pas sautées avant le `Split` | `if (lignes[i].Trim() == "") continue;` | ✅ |
 
---
 
## Limites
 
- Tout le fichier est réécrit à chaque modification. C'est très bien pour un petit commerce, mais ce serait lent avec des dizaines de milliers de produits.
- Si on supprime le produit qui a le plus grand numéro puis qu'on relance le programme, ce numéro peut être redonné à un nouveau produit. Ce n'est pas gênant ici, parce que rien d'autre n'utilise les anciens numéros, mais il faudrait enregistrer le compteur dans le fichier pour l'éviter.
- Si deux personnes lancent le programme en même temps sur le même fichier, la dernière sauvegarde écrase l'autre.
- Le nom d'un produit ne peut pas contenir de `;`, parce que c'est le séparateur du fichier.
---
 
## Livrables
 
| Livrable | Où | État |
|---|---|---|
| Code source complet | section « Code source » (3 fichiers) | ✅ |
| Format du fichier de persistance documenté | section 3, « Format du fichier stock.csv » | ✅ |
| Preuve de persistance (avant/après redémarrage) | section 5 : tableau avant / fichier / après + captures 13 à 17 | ✅ |
 

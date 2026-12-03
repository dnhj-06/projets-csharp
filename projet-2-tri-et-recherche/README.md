# Projet 2 — Algorithme de tri et de recherche appliqué à un jeu de données
 
**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications (319)
**Classe :** E1A
**Auteur :** Drilon Nuhija
**Date :** 02.12.2026
**Outils :** C# / .NET 10 (SDK 10.0.403), VS Code, application console
 
---
 
## Contexte
 
Une entreprise veut trier et rechercher rapidement dans une liste de plusieurs centaines de clients. J'ai écrit un tri et deux recherches à la main, sans les méthodes de C#, puis j'ai comparé leurs temps avec `Array.Sort` et `List.Find`.
 
### Résumé
 
| Élément | Résultat |
|---|---|
| Jeu de données | clients générés (nom, prénom, ville), de 100 à 5000 |
| Tri manuel | tri à bulles |
| Recherches manuelles | recherche linéaire et recherche dichotomique |
| Vérifications | 9 / 9 `[OK]` ✅ |
| Mesures | 3 lancements, 5 essais par mesure |
| Tri à bulles vs `Array.Sort` (5000 clients) | 92,6 ms contre 0,58 ms, environ 160 fois plus lent |
| Linéaire vs dichotomique (5000 clients) | 2,64 ms contre 0,06 ms pour 1000 recherches |
 
---
 
## 1. Générer ou importer un jeu de données clients
 
J'ai choisi de **générer** les clients plutôt que d'importer un fichier. Comme ça, je peux créer autant de clients que je veux (100, 500, 1000, 5000) pour comparer les temps.
 
Chaque client a un `Id`, un `Nom`, un `Prenom` et une `Ville`. Le nom et le prénom sont tirés au hasard dans des listes (32 noms, 24 prénoms, 8 villes). La clé utilisée pour trier et chercher est `NomComplet` (« Nom Prénom »).
 
Le `Random` est créé avec une graine fixe (`new Random(42)`). Il donne donc toujours les mêmes clients à chaque lancement, et les tests peuvent être refaits à l'identique. Les 5 premiers clients sont les mêmes dans mes 3 lancements :
 
```
500 clients générés. Les 5 premiers :
[1] Girard Lea (Lausanne)
[2] Bertrand Louis (Carouge)
[3] Mercier Arthur (Lausanne)
[4] Dupont Chloe (Carouge)
[5] Bertrand Manon (Vernier)
```
 
Comme il n'y a que 32 × 24 = 768 combinaisons nom + prénom, certains clients ont le même nom complet quand il y en a beaucoup. Ce n'est pas un problème pour le tri ; pour la recherche, on renvoie le premier client trouvé avec ce nom.
 
---
 
## 2. Implémenter un algorithme de tri manuel
 
J'ai fait un **tri à bulles** (`Algorithmes.TriBulles`) :
 
1. on parcourt le tableau et on compare chaque client avec son voisin
2. s'ils sont dans le mauvais ordre, on les échange
3. après un passage, le plus grand nom est arrivé à la fin, donc le passage suivant peut s'arrêter une case avant
4. si un passage ne fait aucun échange, le tableau est trié et on s'arrête
Pourquoi le tri à bulles : c'est le tri le plus simple à écrire et à expliquer. Il est lent sur beaucoup de données, et c'est justement intéressant pour la comparaison avec `Array.Sort`.
 
La comparaison de deux clients se fait avec `string.CompareOrdinal` sur `NomComplet`. J'utilise la même fonction `Comparer` pour `Array.Sort`, sinon les deux tris ne trieraient pas de la même façon et on ne pourrait pas comparer leurs résultats.
 
---
 
## 3. Implémenter une recherche manuelle
 
J'ai fait les deux recherches :
 
| Recherche | Comment elle marche | Condition |
|---|---|---|
| Linéaire (`RechercheLineaire`) | regarde les clients un par un jusqu'à trouver le nom | aucune, marche sur un tableau pas trié |
| Dichotomique (`RechercheDichotomique`) | regarde le client du milieu, garde la moitié où le nom peut être, et recommence | le tableau **doit être trié** |
 
Les deux renvoient le client trouvé, ou `null` si le nom n'existe pas.
 
### Vérifications
 
Avant de mesurer les temps, le programme vérifie que mes algorithmes donnent les bons résultats. Les 9 vérifications sont `[OK]` dans les 3 lancements :
 
| Vérification | Ce qui est testé | Résultat |
|---|---|---|
| Tri à bulles = `Array.Sort` | 500 clients triés par mon tri et par `Array.Sort` : même ordre, client par client | ✅ |
| Tableau vide | le tri ne plante pas | ✅ |
| Un seul client | le client reste à sa place | ✅ |
| Tableau déjà trié | l'ordre ne change pas | ✅ |
| Linéaire, nom présent | trouve « Lefebvre Lea », le même client que `List.Find` | ✅ |
| Dichotomique, nom présent | trouve « Lefebvre Lea » | ✅ |
| Linéaire, nom absent | « Zidane Zinedine » : renvoie `null` | ✅ |
| Dichotomique, nom absent | « Zidane Zinedine » : renvoie `null` | ✅ |
| `List.Find`, nom absent | « Zidane Zinedine » : renvoie `null` | ✅ |
 
```
=== 2. Vérifications ===
[OK]     Tri à bulles = Array.Sort (500 clients)
[OK]     Tri d'un tableau vide (pas de plantage)
[OK]     Tri d'un tableau d'un seul client
[OK]     Tri d'un tableau déjà trié
[OK]     Recherche linéaire trouve "Lefebvre Lea"
[OK]     Recherche dichotomique trouve "Lefebvre Lea"
[OK]     Recherche linéaire : "Zidane Zinedine" pas trouvé
[OK]     Recherche dichotomique : "Zidane Zinedine" pas trouvé
[OK]     List.Find : "Zidane Zinedine" pas trouvé
```
 
---
 
## 4. Comparer les temps d'exécution avec Array.Sort/List.Find natifs
 
Comment j'ai mesuré :
 
- chronomètre `Stopwatch` autour de chaque opération
- 4 tailles : 100, 500, 1000 et 5000 clients
- chaque mesure est faite **5 fois**, le programme affiche la moyenne
- chaque tri se fait sur une **copie** du tableau, pour que tous les tris partent des mêmes données dans le même désordre
- pour les recherches, une seule recherche est trop rapide pour être mesurée, donc je mesure **1000 recherches** d'affilée (une sur deux avec un nom qui existe, une sur deux avec un nom qui n'existe pas)
- la recherche dichotomique se fait sur le tableau trié par mon tri à bulles
- deux passages « pour rien » avant les mesures : au début, .NET compile et optimise le code pendant qu'il tourne, et les premiers temps sont faussés
- lancé en mode Release (`dotnet run -c Release`), la version optimisée du programme
- j'ai lancé le programme **3 fois** pour vérifier que les temps sont stables
![01_execution_1](https://hackmd.io/_uploads/HkmcC8T1Xx.png)

 
![02_execution_2](https://hackmd.io/_uploads/BJaUR8T1Ql.png)

 
![03_execution_3](https://hackmd.io/_uploads/HkQPCL61Xl.png)

 
### Résultats des 3 lancements (en ms)
 
Tri (un tri complet) :
 
| Clients | Tri bulles L1 | L2 | L3 | `Array.Sort` L1 | L2 | L3 |
|---|---|---|---|---|---|---|
| 100 | 0,039 | 0,042 | 0,039 | 0,004 | 0,004 | 0,004 |
| 500 | 1,044 | 1,018 | 1,067 | 0,041 | 0,040 | 0,040 |
| 1000 | 4,016 | 4,329 | 4,086 | 0,094 | 0,216 | 0,096 |
| 5000 | 92,585 | 91,423 | 93,899 | 0,564 | 0,582 | 0,598 |
 
Recherche (1000 recherches) :
 
| Clients | Linéaire L1 | L2 | L3 | `List.Find` L1 | L2 | L3 | Dichotomique L1 | L2 | L3 |
|---|---|---|---|---|---|---|---|---|---|
| 100 | 0,057 | 0,062 | 0,068 | 0,117 | 0,113 | 0,118 | 0,013 | 0,013 | 0,013 |
| 500 | 0,327 | 0,321 | 0,340 | 0,483 | 0,463 | 0,541 | 0,032 | 0,032 | 0,039 |
| 1000 | 0,640 | 0,837 | 0,678 | 1,241 | 0,888 | 1,212 | 0,050 | 0,046 | 0,044 |
| 5000 | 2,515 | 2,676 | 2,714 | 3,466 | 3,441 | 3,449 | 0,059 | 0,065 | 0,068 |
 
Les 3 lancements donnent presque les mêmes temps. Il y a deux écarts, tous les deux au lancement 2 avec 1000 clients : `Array.Sort` (0,216 au lieu d'environ 0,095) et `List.Find` (0,888 au lieu d'environ 1,2). À ces durées (moins d'une milliseconde), un petit ralentissement de Windows au mauvais moment suffit à changer la mesure.
 
---
 
## 5. Documenter les résultats de la comparaison
 
### Tableau comparatif (moyenne des 3 lancements, en ms)
 
| Clients | Tri bulles | `Array.Sort` | Linéaire (×1000) | `List.Find` (×1000) | Dichotomique (×1000) |
|---|---|---|---|---|---|
| 100 | 0,040 | 0,004 | 0,062 | 0,116 | 0,013 |
| 500 | 1,043 | 0,040 | 0,329 | 0,496 | 0,034 |
| 1000 | 4,144 | 0,135 | 0,718 | 1,114 | 0,047 |
| 5000 | 92,636 | 0,581 | 2,635 | 3,452 | 0,064 |
 
Combien de fois plus lent :
 
| Clients | Tri bulles / `Array.Sort` | Linéaire / dichotomique |
|---|---|---|
| 100 | ×10 | ×5 |
| 500 | ×26 | ×10 |
| 1000 | ×31 | ×15 |
| 5000 | ×159 | ×41 |
 
Plus il y a de clients, plus l'écart grandit.
 
### Note sur les complexités observées
 
| Algorithme | Complexité | Ce que ça veut dire | Observé de 1000 à 5000 clients (×5) |
|---|---|---|---|
| Tri à bulles | O(n²) | 2× plus de clients = environ 4× plus de temps | ×22,4 (théorie : ×25) |
| `Array.Sort` | O(n log n) | un peu plus que proportionnel | ×4,3 (théorie : environ ×6) |
| Recherche linéaire | O(n) | proportionnel au nombre de clients | ×3,7 (théorie : ×5) |
| `List.Find` | O(n) | pareil, elle regarde aussi les éléments un par un | ×3,1 (théorie : ×5) |
| Recherche dichotomique | O(log n) | presque rien ne change quand n grandit | ×1,4 |
 
**Tri à bulles, O(n²) :** pour chaque passage, on compare presque tous les voisins, et il peut y avoir presque autant de passages que de clients. Pour 5000 clients, ça fait jusqu'à environ 12,5 millions de comparaisons. On le voit dans les mesures : de 500 à 1000 clients (×2), le temps est multiplié par **4,0** ; de 1000 à 5000 (×5), par **22,4**. C'est très proche de n².
 
**`Array.Sort`, O(n log n) :** C# utilise un tri bien plus malin (introsort, une variante du tri rapide). Pour 5000 clients, il ne fait qu'environ 60 000 comparaisons. Résultat : 0,58 ms au lieu de 92,6 ms.
 
**Recherche linéaire et `List.Find`, O(n) :** dans le pire cas (nom absent), on regarde tous les clients. Le temps augmente avec n, mais beaucoup moins vite que le tri à bulles. Les mesures sont un peu en dessous de ×5 entre 1000 et 5000 clients, parce qu'une partie du temps ne dépend pas du nombre de clients (la boucle sur les 1000 noms, l'appel de la méthode).
 
`List.Find` est un peu **plus lente** que ma recherche linéaire (×1,3 à ×1,9). Elle fait la même chose, mais elle appelle une fonction (la lambda `c => c.NomComplet == nom`) pour chaque client, alors que ma boucle compare directement.
 
**Recherche dichotomique, O(log n) :** à chaque étape, on enlève la moitié des clients. Pour 5000 clients, il faut au maximum environ 13 comparaisons au lieu de 5000. Le temps passe seulement de 0,047 à 0,064 ms entre 1000 et 5000 clients. Elle a une condition : le tableau doit être trié avant. Ça vaut le coup si on fait beaucoup de recherches sur la même liste, parce qu'on ne trie qu'une fois.
 
### Conclusion
 
- Pour trier, il faut utiliser `Array.Sort` : le tri à bulles est simple à comprendre, mais beaucoup trop lent dès quelques milliers de clients.
- Pour chercher plusieurs fois dans la même liste, il vaut mieux la trier une fois puis faire des recherches dichotomiques.
- Pour une seule recherche dans une liste pas triée, une recherche linéaire suffit.
---
 
## Code source
 
Le projet contient 4 fichiers : `Client.cs` (un client), `Generateur.cs` (création des clients), `Algorithmes.cs` (mon tri et mes recherches) et `Program.cs` (vérifications et mesures).
 
<details>
<summary>Client.cs</summary>
```csharp
namespace TriRecherche;
 
public class Client
{
    public int Id { get; }
    public string Nom { get; }
    public string Prenom { get; }
    public string Ville { get; }
 
    // clé utilisée pour trier et chercher : "Nom Prénom"
    public string NomComplet { get; }
 
    public Client(int id, string nom, string prenom, string ville)
    {
        Id = id;
        Nom = nom;
        Prenom = prenom;
        Ville = ville;
        NomComplet = nom + " " + prenom;
    }
 
    public override string ToString()
    {
        return $"[{Id}] {NomComplet} ({Ville})";
    }
}
```
</details>
<details>
<summary>Generateur.cs</summary>
```csharp
namespace TriRecherche;
 
// Crée une liste de clients au hasard à partir de listes de noms.
// Le Random a toujours la même graine (42), donc on obtient
// toujours les mêmes clients : les tests sont refaisables.
public static class Generateur
{
    private static string[] noms =
    {
        "Martin", "Bernard", "Dubois", "Thomas", "Robert", "Richard", "Petit", "Durand",
        "Leroy", "Moreau", "Simon", "Laurent", "Lefebvre", "Michel", "Garcia", "David",
        "Bertrand", "Roux", "Vincent", "Fournier", "Morel", "Girard", "Andre", "Mercier",
        "Dupont", "Lambert", "Bonnet", "Francois", "Martinez", "Legrand", "Muller", "Rossi"
    };
 
    private static string[] prenoms =
    {
        "Lucas", "Emma", "Hugo", "Lea", "Louis", "Chloe", "Nathan", "Manon",
        "Adam", "Ines", "Noah", "Sarah", "Arthur", "Camille", "Liam", "Julie",
        "Ethan", "Zoe", "Leo", "Alice", "Yanis", "Lina", "Gabriel", "Nora"
    };
 
    private static string[] villes =
    {
        "Genève", "Lausanne", "Carouge", "Vernier", "Lancy", "Meyrin", "Nyon", "Onex"
    };
 
    public static Client[] Generer(int nombre)
    {
        Random random = new Random(42);
        Client[] clients = new Client[nombre];
 
        for (int i = 0; i < nombre; i++)
        {
            string nom = noms[random.Next(noms.Length)];
            string prenom = prenoms[random.Next(prenoms.Length)];
            string ville = villes[random.Next(villes.Length)];
            clients[i] = new Client(i + 1, nom, prenom, ville);
        }
 
        return clients;
    }
}
```
</details>
<details>
<summary>Algorithmes.cs</summary>
```csharp
namespace TriRecherche;
 
// Mes algorithmes, écrits à la main (sans Array.Sort, Find, etc.).
public static class Algorithmes
{
    // compare deux clients par "Nom Prénom"
    // < 0 si a vient avant b, 0 si égaux, > 0 si a vient après b
    public static int Comparer(Client a, Client b)
    {
        return string.CompareOrdinal(a.NomComplet, b.NomComplet);
    }
 
    // Tri à bulles : on parcourt le tableau et on échange deux voisins
    // s'ils sont dans le mauvais ordre. Après chaque passage, le plus grand
    // élément restant est "remonté" à la fin, donc on peut s'arrêter un cran avant.
    // Si un passage ne fait aucun échange, le tableau est déjà trié.
    public static void TriBulles(Client[] t)
    {
        for (int fin = t.Length - 1; fin > 0; fin--)
        {
            bool echange = false;
 
            for (int i = 0; i < fin; i++)
            {
                if (Comparer(t[i], t[i + 1]) > 0)
                {
                    Client temp = t[i];
                    t[i] = t[i + 1];
                    t[i + 1] = temp;
                    echange = true;
                }
            }
 
            if (!echange)
                break;
        }
    }
 
    // Recherche linéaire : on regarde les clients un par un.
    // Marche même si le tableau n'est pas trié.
    public static Client? RechercheLineaire(Client[] t, string nomComplet)
    {
        for (int i = 0; i < t.Length; i++)
        {
            if (t[i].NomComplet == nomComplet)
                return t[i];
        }
        return null;
    }
 
    // Recherche dichotomique : le tableau DOIT être trié.
    // On regarde le milieu, puis on garde seulement la moitié
    // où le nom peut se trouver, et on recommence.
    public static Client? RechercheDichotomique(Client[] t, string nomComplet)
    {
        int debut = 0;
        int fin = t.Length - 1;
 
        while (debut <= fin)
        {
            int milieu = (debut + fin) / 2;
            int c = string.CompareOrdinal(t[milieu].NomComplet, nomComplet);
 
            if (c == 0)
                return t[milieu];
            else if (c < 0)
                debut = milieu + 1; // le nom est dans la moitié droite
            else
                fin = milieu - 1;   // le nom est dans la moitié gauche
        }
        return null;
    }
}
```
</details>
<details>
<summary>Program.cs</summary>
```csharp
using System.Diagnostics;
using TriRecherche;
 
Console.OutputEncoding = System.Text.Encoding.UTF8;
 
// 1. Jeu de données
 
Client[] clients = Generateur.Generer(500);
Console.WriteLine("=== 1. Jeu de données ===");
Console.WriteLine(clients.Length + " clients générés. Les 5 premiers :");
for (int i = 0; i < 5; i++)
    Console.WriteLine(clients[i]);
 
// 2. Vérifications
 
Console.WriteLine();
Console.WriteLine("=== 2. Vérifications ===");
 
// mon tri doit donner le même ordre que Array.Sort
Client[] triMoi = (Client[])clients.Clone();
Client[] triNatif = (Client[])clients.Clone();
Algorithmes.TriBulles(triMoi);
Array.Sort(triNatif, Algorithmes.Comparer);
Verifier("Tri à bulles = Array.Sort (500 clients)", MemeOrdre(triMoi, triNatif));
 
Client[] vide = new Client[0];
Algorithmes.TriBulles(vide);
Verifier("Tri d'un tableau vide (pas de plantage)", vide.Length == 0);
 
Client[] un = { clients[0] };
Algorithmes.TriBulles(un);
Verifier("Tri d'un tableau d'un seul client", un[0] == clients[0]);
 
Client[] dejaTrie = (Client[])triNatif.Clone();
Algorithmes.TriBulles(dejaTrie);
Verifier("Tri d'un tableau déjà trié", MemeOrdre(dejaTrie, triNatif));
 
// recherches : un nom qui existe et un qui n'existe pas
string present = clients[123].NomComplet;
string absent = "Zidane Zinedine";
List<Client> liste = new List<Client>(clients);
 
Client? r1 = Algorithmes.RechercheLineaire(clients, present);
Client? r2 = liste.Find(c => c.NomComplet == present);
Verifier($"Recherche linéaire trouve \"{present}\"", r1 != null && r1 == r2);
 
Client? r3 = Algorithmes.RechercheDichotomique(triMoi, present);
Verifier($"Recherche dichotomique trouve \"{present}\"", r3 != null && r3.NomComplet == present);
 
Verifier($"Recherche linéaire : \"{absent}\" pas trouvé", Algorithmes.RechercheLineaire(clients, absent) == null);
Verifier($"Recherche dichotomique : \"{absent}\" pas trouvé", Algorithmes.RechercheDichotomique(triMoi, absent) == null);
Verifier($"List.Find : \"{absent}\" pas trouvé", liste.Find(c => c.NomComplet == absent) == null);
 
// 3. Mesures
 
Console.WriteLine();
Console.WriteLine("=== 3. Mesures (moyenne de 5 essais, en ms) ===");
Console.WriteLine("Recherches : 1000 recherches à chaque fois (moitié de noms présents, moitié absents)");
Console.WriteLine();
Console.WriteLine("Clients | Tri bulles | Array.Sort | Rech. linéaire | List.Find | Rech. dichotomique");
 
int[] tailles = { 100, 500, 1000, 5000 };
 
// deux passages "pour rien" avant de mesurer : au début, .NET compile
// et optimise le code pendant qu'il tourne, les premiers temps sont faussés
Mesurer(Generateur.Generer(1000));
Thread.Sleep(500);
Mesurer(Generateur.Generer(1000));
 
foreach (int n in tailles)
{
    double[] r = Mesurer(Generateur.Generer(n));
    Console.WriteLine($"{n,7} | {r[0],10:F3} | {r[1],10:F3} | {r[2],14:F3} | {r[3],9:F3} | {r[4],18:F3}");
}
 
Console.WriteLine();
Console.WriteLine("Terminé.");
 
 
// Renvoie les 5 temps moyens : tri bulles, Array.Sort, linéaire, List.Find, dichotomique
static double[] Mesurer(Client[] donnees)
{
    int essais = 5;
    double[] total = new double[5];
 
    // 1000 noms à chercher : un nom présent, puis un nom absent, etc.
    string[] aChercher = new string[1000];
    for (int i = 0; i < aChercher.Length; i++)
    {
        if (i % 2 == 0)
            aChercher[i] = donnees[(i * 7) % donnees.Length].NomComplet;
        else
            aChercher[i] = "Absent Numero" + i;
    }
 
    List<Client> liste = new List<Client>(donnees);
    Stopwatch chrono = new Stopwatch();
 
    for (int e = 0; e < essais; e++)
    {
        // tri à bulles (sur une copie, pour garder les données d'origine)
        Client[] copie = (Client[])donnees.Clone();
        chrono.Restart();
        Algorithmes.TriBulles(copie);
        chrono.Stop();
        total[0] += chrono.Elapsed.TotalMilliseconds;
 
        // Array.Sort
        Client[] copie2 = (Client[])donnees.Clone();
        chrono.Restart();
        Array.Sort(copie2, Algorithmes.Comparer);
        chrono.Stop();
        total[1] += chrono.Elapsed.TotalMilliseconds;
 
        // recherche linéaire
        chrono.Restart();
        foreach (string nom in aChercher)
            Algorithmes.RechercheLineaire(donnees, nom);
        chrono.Stop();
        total[2] += chrono.Elapsed.TotalMilliseconds;
 
        // List.Find
        chrono.Restart();
        foreach (string nom in aChercher)
            liste.Find(c => c.NomComplet == nom);
        chrono.Stop();
        total[3] += chrono.Elapsed.TotalMilliseconds;
 
        // recherche dichotomique (sur le tableau trié)
        chrono.Restart();
        foreach (string nom in aChercher)
            Algorithmes.RechercheDichotomique(copie, nom);
        chrono.Stop();
        total[4] += chrono.Elapsed.TotalMilliseconds;
    }
 
    for (int i = 0; i < 5; i++)
        total[i] = total[i] / essais;
 
    return total;
}
 
static bool MemeOrdre(Client[] a, Client[] b)
{
    if (a.Length != b.Length)
        return false;
    for (int i = 0; i < a.Length; i++)
    {
        if (a[i].NomComplet != b[i].NomComplet)
            return false;
    }
    return true;
}
 
static void Verifier(string texte, bool ok)
{
    Console.WriteLine((ok ? "[OK]     " : "[ERREUR] ") + texte);
}
```
</details>
---
 
## Incidents rencontrés
 
Aucun incident sur ce projet. Le projet était réglé dès le départ en .NET 10 (`net10.0`), la version installée sur mon PC. Je n'ai donc pas eu l'erreur du projet 1 (.NET 8 introuvable).
 
---
 
## Limites
 
- Les temps dépendent du PC. Sur un autre ordinateur, les valeurs changent, mais les rapports entre les algorithmes (×4 quand on double pour le tri à bulles, etc.) restent les mêmes.
- En dessous de 0,1 ms, les mesures sont peu précises : quelques microsecondes d'écart changent beaucoup le résultat.
- Les clients sont générés et pas importés d'un vrai fichier.
- Je n'ai fait qu'un seul tri manuel. Un tri par insertion ou un tri fusion aurait donné d'autres résultats à comparer.
---
 
## Livrables
 
| Livrable | Où | État |
|---|---|---|
| Code source des algorithmes | section « Code source » (`Algorithmes.cs` + les 3 autres fichiers) | ✅ |
| Tableau comparatif des performances | section 4 (3 lancements) et section 5 (moyennes) | ✅ |
| Note explicative sur les complexités observées | section 5, « Note sur les complexités observées » | ✅ |
 

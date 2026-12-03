# Projet 1 — Application de gestion d'une bibliothèque (console)

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications (319)
**Classe :** E1A
**Auteur :** Drilon Nuhija
**Date :** 30.11.2026
**Outils :** C# / .NET 10 (SDK 10.0.403), VS Code, application console

---

## Contexte

Une bibliothèque associative veut une petite application console pour gérer ses livres et ses emprunts. Le programme permet d'ajouter et de lister des livres et des membres, d'emprunter et de rendre un livre, et refuse ce qui n'est pas possible (par exemple emprunter un livre déjà emprunté).

### Résumé

| Élément | Résultat |
|---|---|
| Classes | `Livre`, `Membre`, `Emprunt`, `Bibliotheque` + `Program` (menu) |
| Fonctions | ajout / liste des livres, ajout / liste des membres, emprunt, retour, emprunts en cours |
| Cas d'erreur gérés | livre déjà emprunté, livre inconnu, membre inconnu, retour d'un livre pas emprunté, champs vides, année invalide, lettres au lieu d'un nombre, mauvais choix de menu |
| Tests manuels | 13 tests, 13 ✅ |
| Compilation | 0 erreur, 0 avertissement ✅ |

---

## 1. Modéliser les classes nécessaires

| Classe | Rôle | Attributs |
|---|---|---|
| `Livre` | un livre de la bibliothèque | `Id`, `Titre`, `Auteur`, `Annee`, `EstDisponible` |
| `Membre` | une personne qui peut emprunter | `Id`, `Nom` |
| `Emprunt` | relie un livre au membre qui l'a pris | `Livre`, `Membre`, `DateEmprunt`, `DateRetour` |
| `Bibliotheque` | contient les listes et les règles | `livres`, `membres`, `emprunts` |

`Program.cs` s'occupe seulement du menu : il lit ce que l'utilisateur tape et appelle les méthodes de `Bibliotheque`. Toutes les vérifications sont dans `Bibliotheque`.

Pourquoi ces choix :

- Chaque livre et chaque membre a un numéro (`Id`), parce que deux livres peuvent avoir le même titre. Le numéro est donné automatiquement avec un compteur.
- J'ai fait une classe `Emprunt` à part au lieu de mettre juste « emprunté par » dans `Livre`. Comme ça on garde la date d'emprunt, la date de retour, et les anciens emprunts restent dans la liste.
- `DateRetour` est `null` tant que le livre n'est pas rendu. `EstEnCours()` regarde juste si elle est `null`.
- Les méthodes qui peuvent échouer renvoient `true` ou `false`, avec un message dans `out string message`. Le programme ne plante pas, il affiche le message et revient au menu.

### Diagramme de classes

```mermaid
classDiagram
    class Livre {
        +int Id
        +string Titre
        +string Auteur
        +int Annee
        +bool EstDisponible
    }
    class Membre {
        +int Id
        +string Nom
    }
    class Emprunt {
        +Livre Livre
        +Membre Membre
        +DateTime DateEmprunt
        +DateTime? DateRetour
        +EstEnCours() bool
        +Cloturer()
    }
    class Bibliotheque {
        -List~Livre~ livres
        -List~Membre~ membres
        -List~Emprunt~ emprunts
        +AjouterLivre()
        +ListerLivres()
        +AjouterMembre()
        +ListerMembres()
        +Emprunter()
        +Retourner()
        +ListerEmpruntsEnCours()
    }
    Bibliotheque "1" o-- "*" Livre
    Bibliotheque "1" o-- "*" Membre
    Bibliotheque "1" o-- "*" Emprunt
    Emprunt "*" --> "1" Livre
    Emprunt "*" --> "1" Membre
```

Version texte :

```
Bibliotheque
  - livres   : liste de Livre
  - membres  : liste de Membre
  - emprunts : liste de Emprunt
  + AjouterLivre(), ListerLivres()
  + AjouterMembre(), ListerMembres()
  + Emprunter(), Retourner()
  + ListerEmpruntsEnCours()

Livre    : Id, Titre, Auteur,
           Annee, EstDisponible
Membre   : Id, Nom
Emprunt  : Livre, Membre,
           DateEmprunt, DateRetour
           EstEnCours(), Cloturer()

Bibliotheque 1 --- * Livre
Bibliotheque 1 --- * Membre
Bibliotheque 1 --- * Emprunt
Emprunt      * --- 1 Livre
Emprunt      * --- 1 Membre
```

La bibliothèque contient plusieurs livres, membres et emprunts. Un emprunt concerne un seul livre et un seul membre. Un livre peut avoir plusieurs emprunts dans le temps, mais un seul en cours.

📸 *Capture 01 — `dotnet --version` (10.0.403) et lancement du programme*

![Capture 01 — dotnet --version (10.0.403) et lancement du programme](https://hackmd.io/_uploads/ry7WibikQg.png)

📸 *Capture 02 — Fichiers du projet dans VS Code*

![Capture 02 — Fichiers du projet dans VS Code](https://hackmd.io/_uploads/HJY-oZi1Qe.png)

---

## 2. Implémenter l'ajout et la liste des livres

`AjouterLivre` refuse un titre ou un auteur vide, et une année négative ou dans le futur. Sinon il crée le livre avec le prochain numéro et l'ajoute à la liste.

`ListerLivres` renvoie la liste. Le menu affiche chaque livre avec son état (`disponible` ou `emprunté`) grâce au `ToString()` de `Livre`.

Au lancement, le programme ajoute déjà 3 livres et 2 membres, pour pouvoir tester sans tout retaper :

| N° | Livre | Auteur | Année |
|---|---|---|---|
| 1 | Le Petit Prince | Antoine de Saint-Exupéry | 1943 |
| 2 | L'Étranger | Albert Camus | 1942 |
| 3 | Harry Potter à l'école des sorciers | J.K. Rowling | 1997 |

| N° | Membre |
|---|---|
| 1 | Alice Martin |
| 2 | Karim Haddad |

Menu affiché au lancement (capture 01) :

```
===== BIBLIOTHÈQUE =====
1. Ajouter un livre
2. Lister les livres
3. Ajouter un membre
4. Lister les membres
5. Emprunter un livre
6. Rendre un livre
7. Emprunts en cours
0. Quitter
Votre choix :
```

---

## 3. Implémenter l'emprunt et le retour d'un livre

`Emprunter(idLivre, idMembre)` :

1. cherche le livre, erreur s'il n'existe pas
2. cherche le membre, erreur s'il n'existe pas
3. erreur si le livre est déjà emprunté
4. sinon crée un `Emprunt` et met `EstDisponible` à `false`

`Retourner(idLivre)` :

1. cherche le livre, erreur s'il n'existe pas
2. cherche son emprunt en cours, erreur s'il n'y en a pas
3. sinon met la date de retour (`Cloturer()`) et remet `EstDisponible` à `true`

Un emprunt terminé reste dans la liste `emprunts`, mais il n'apparaît plus dans « Emprunts en cours ».

---

## 4. Gérer les cas d'erreur (livre déjà emprunté)

| Cas | Vérifié dans | Message |
|---|---|---|
| Livre déjà emprunté | `Emprunter` | `Erreur : "Le Petit Prince" est déjà emprunté par Alice Martin.` |
| Livre inconnu | `Emprunter`, `Retourner` | `Erreur : aucun livre avec le numéro 99.` |
| Membre inconnu | `Emprunter` | `Erreur : aucun membre avec le numéro 42.` |
| Rendre un livre pas emprunté | `Retourner` | `Erreur : "Harry Potter à l'école des sorciers" n'est pas emprunté.` |
| Titre ou auteur vide | `AjouterLivre` | `Erreur : le titre et l'auteur sont obligatoires.` |
| Année invalide | `AjouterLivre` | `Erreur : année invalide.` |
| Lettres au lieu d'un nombre | `LireNombre` (Program.cs) | `Il faut taper un nombre.` et la question est reposée |
| Mauvais choix dans le menu | `switch` (Program.cs) | `Choix invalide.` |

Pour lire les numéros j'utilise `int.TryParse` et pas `int.Parse` : avec `int.Parse("abc")` le programme plante, alors que `TryParse` renvoie juste `false` et on peut reposer la question.

---

## 5. Tester le programme avec plusieurs scénarios

Chaque test part d'un programme qui vient d'être lancé (3 livres, 2 membres, aucun emprunt).

| N° | Test | Saisies | Attendu | Obtenu | |
|---|---|---|---|---|---|
| T01 | Liste au démarrage | `2` | 3 livres disponibles | 3 livres, tous `disponible` | ✅ |
| T02 | Ajout d'un livre | `1`, `Les misérables`, `Victor Hugo`, `1862`, puis `2` | livre n°4 ajouté | `Livre ajouté avec le numéro 4.` et [4] dans la liste | ✅ |
| T03 | Ajout sans titre | `1`, des espaces, `Victor Hugo`, `1862` | refusé | `Erreur : le titre et l'auteur sont obligatoires.` | ✅ |
| T04 | Année dans le futur | `1`, `Dune`, `Frank Herbert`, `3000` | refusé | `Erreur : année invalide.` | ✅ |
| T05 | Emprunt | `5`, `1`, `1`, puis `2` et `7` | livre 1 emprunté par Alice | message OK, livre 1 `emprunté`, 1 emprunt en cours | ✅ |
| T06 | Livre déjà emprunté | `5`, `1`, `1`, puis `5`, `1`, `2` | 2e emprunt refusé | `Erreur : "Le Petit Prince" est déjà emprunté par Alice Martin.` | ✅ |
| T07 | Livre inconnu | `5`, `99`, `1` | refusé | `Erreur : aucun livre avec le numéro 99.` | ✅ |
| T08 | Membre inconnu | `5`, `2`, `42` | refusé | `Erreur : aucun membre avec le numéro 42.` | ✅ |
| T09 | Retour | `5`, `1`, `1`, puis `6`, `1`, puis `2` et `7` | livre 1 de nouveau disponible | `"Le Petit Prince" a été rendu par Alice Martin.`, livre 1 `disponible`, `Aucun emprunt en cours.` | ✅ |
| T10 | Rendre un livre pas emprunté | `6`, `3` | refusé | `Erreur : "Harry Potter à l'école des sorciers" n'est pas emprunté.` | ✅ |
| T11 | Lettres au lieu d'un numéro | `5`, `abc`, `2`, `1` | question reposée, puis emprunt OK | `Il faut taper un nombre.` puis `"L'Étranger" est maintenant emprunté par Alice Martin.` | ✅ |
| T12 | Mauvais choix de menu | `9` | message, retour au menu | `Choix invalide.` | ✅ |
| T13 | Réemprunt après retour | `5`, `1`, `1`, `6`, `1`, `5`, `1`, `2`, puis `7` | Karim peut prendre le livre rendu | `"Le Petit Prince" est maintenant emprunté par Karim Haddad.`, un seul emprunt en cours | ✅ |

13 tests, 13 réussis. T01, T02, T05, T09 et T13 testent les cas normaux, les autres testent les erreurs de la section 4.

Sortie de T06 (livre déjà emprunté) :

```
Numéro du livre : 1
Numéro du membre : 1
"Le Petit Prince" est maintenant emprunté par Alice Martin.

Numéro du livre : 1
Numéro du membre : 2
Erreur : "Le Petit Prince" est déjà emprunté par Alice Martin.
```

Sortie de T09 (retour) :

```
Numéro du livre rendu : 1
"Le Petit Prince" a été rendu par Alice Martin.

[1] Le Petit Prince - Antoine de Saint-Exupéry (1943) : disponible
[2] L'Étranger - Albert Camus (1942) : disponible
[3] Harry Potter à l'école des sorciers - J.K. Rowling (1997) : disponible

Aucun emprunt en cours.
```

📸 *Capture 03 — T01 liste au démarrage*

![Capture 03 — T01 liste au démarrage](https://hackmd.io/_uploads/r1mQsZoJQx.png)

📸 *Capture 04 — T02 ajout de « Les misérables »*

![Capture 04 — T02 ajout de « Les misérables »](https://hackmd.io/_uploads/HJguQobi1ml.png)

📸 *Capture 05 — T03 ajout sans titre refusé*

![Capture 05 — T03 ajout sans titre refusé](https://hackmd.io/_uploads/BJs7s-sJ7g.png)

📸 *Capture 06 — T04 année 3000 refusée*

![Capture 06 — T04 année 3000 refusée](https://hackmd.io/_uploads/Hy5No-ik7x.png)

📸 *Capture 07 — T05 emprunt du livre 1 par Alice*

![Capture 07 — T05 emprunt du livre 1 par Alice](https://hackmd.io/_uploads/BkTDs-iJQl.png)

📸 *Capture 08 — T05 emprunts en cours*

![Capture 08 — T05 emprunts en cours](https://hackmd.io/_uploads/SyB_iWiymx.png)

📸 *Capture 09 — T06 livre déjà emprunté*

![Capture 09 — T06 livre déjà emprunté](https://hackmd.io/_uploads/rk1ts-sJ7e.png)

📸 *Capture 10 — T07 livre 99 inconnu*

![Capture 10 — T07 livre 99 inconnu](https://hackmd.io/_uploads/ryEFjbsJQg.png)

📸 *Capture 11 — T08 membre 42 inconnu*

![Capture 11 — T08 membre 42 inconnu](https://hackmd.io/_uploads/BJKYjbjJXg.png)

📸 *Capture 12 — T09 retour du livre 1*

![Capture 12 — T09 retour du livre 1](https://hackmd.io/_uploads/Sk0KjZiy7e.png)

📸 *Capture 13 — T10 livre 3 pas emprunté*

![Capture 13 — T10 livre 3 pas emprunté](https://hackmd.io/_uploads/B1Eqibi1Xg.png)

📸 *Capture 14 — T11 saisie « abc »*

![Capture 14 — T11 saisie « abc »](https://hackmd.io/_uploads/H11si-sk7g.png)

📸 *Capture 15 — T12 choix 9*

![Capture 15 — T12 choix 9](https://hackmd.io/_uploads/S1wsjZo1Qx.png)

📸 *Capture 16 — T13 Alice rend le livre, Karim l'emprunte*

![Capture 16 — T13 Alice rend le livre, Karim l'emprunte](https://hackmd.io/_uploads/rJoojbjkme.png)

📸 *Capture 17 — T13 emprunts en cours (Karim)*

![Capture 17 — T13 emprunts en cours (Karim)](https://hackmd.io/_uploads/BkxhjZoyQg.png)

---

## Code source

<details>
<summary>Livre.cs</summary>

```csharp
namespace GestionBibliotheque;

public class Livre
{
    public int Id { get; }
    public string Titre { get; }
    public string Auteur { get; }
    public int Annee { get; }

    // false quand le livre est emprunté
    public bool EstDisponible { get; set; }

    public Livre(int id, string titre, string auteur, int annee)
    {
        Id = id;
        Titre = titre;
        Auteur = auteur;
        Annee = annee;
        EstDisponible = true;
    }

    // utilisé pour afficher le livre dans la liste
    public override string ToString()
    {
        string etat = EstDisponible ? "disponible" : "emprunté";
        return $"[{Id}] {Titre} - {Auteur} ({Annee}) : {etat}";
    }
}
```
</details>

<details>
<summary>Membre.cs</summary>

```csharp
namespace GestionBibliotheque;

public class Membre
{
    public int Id { get; }
    public string Nom { get; }

    public Membre(int id, string nom)
    {
        Id = id;
        Nom = nom;
    }

    public override string ToString()
    {
        return $"[{Id}] {Nom}";
    }
}
```
</details>

<details>
<summary>Emprunt.cs</summary>

```csharp
namespace GestionBibliotheque;

// un emprunt = un livre + le membre qui l'a pris
public class Emprunt
{
    public Livre Livre { get; }
    public Membre Membre { get; }
    public DateTime DateEmprunt { get; }

    // reste à null tant que le livre n'est pas rendu
    public DateTime? DateRetour { get; private set; }

    public Emprunt(Livre livre, Membre membre)
    {
        Livre = livre;
        Membre = membre;
        DateEmprunt = DateTime.Now;
    }

    public bool EstEnCours()
    {
        return DateRetour == null;
    }

    public void Cloturer()
    {
        DateRetour = DateTime.Now;
    }

    public override string ToString()
    {
        return $"\"{Livre.Titre}\" emprunté par {Membre.Nom} le {DateEmprunt:dd.MM.yyyy}";
    }
}
```
</details>

<details>
<summary>Bibliotheque.cs</summary>

```csharp
namespace GestionBibliotheque;

// Contient les listes et toutes les règles (ajout, emprunt, retour).
// Les méthodes renvoient false si l'opération est refusée,
// et le message explique pourquoi.
public class Bibliotheque
{
    private List<Livre> livres = new List<Livre>();
    private List<Membre> membres = new List<Membre>();
    private List<Emprunt> emprunts = new List<Emprunt>();

    // pour donner un numéro différent à chaque livre / membre
    private int prochainIdLivre = 1;
    private int prochainIdMembre = 1;

    public bool AjouterLivre(string titre, string auteur, int annee, out string message)
    {
        if (titre.Trim() == "" || auteur.Trim() == "")
        {
            message = "Erreur : le titre et l'auteur sont obligatoires.";
            return false;
        }

        if (annee <= 0 || annee > DateTime.Now.Year)
        {
            message = "Erreur : année invalide.";
            return false;
        }

        Livre livre = new Livre(prochainIdLivre, titre.Trim(), auteur.Trim(), annee);
        livres.Add(livre);
        prochainIdLivre++;

        message = "Livre ajouté avec le numéro " + livre.Id + ".";
        return true;
    }

    public List<Livre> ListerLivres()
    {
        return livres;
    }

    // renvoie null si aucun livre n'a ce numéro
    public Livre? TrouverLivre(int id)
    {
        foreach (Livre livre in livres)
        {
            if (livre.Id == id)
                return livre;
        }
        return null;
    }

    public bool AjouterMembre(string nom, out string message)
    {
        if (nom.Trim() == "")
        {
            message = "Erreur : le nom est obligatoire.";
            return false;
        }

        Membre membre = new Membre(prochainIdMembre, nom.Trim());
        membres.Add(membre);
        prochainIdMembre++;

        message = "Membre ajouté avec le numéro " + membre.Id + ".";
        return true;
    }

    public List<Membre> ListerMembres()
    {
        return membres;
    }

    public Membre? TrouverMembre(int id)
    {
        foreach (Membre membre in membres)
        {
            if (membre.Id == id)
                return membre;
        }
        return null;
    }

    public bool Emprunter(int idLivre, int idMembre, out string message)
    {
        Livre? livre = TrouverLivre(idLivre);
        if (livre == null)
        {
            message = "Erreur : aucun livre avec le numéro " + idLivre + ".";
            return false;
        }

        Membre? membre = TrouverMembre(idMembre);
        if (membre == null)
        {
            message = "Erreur : aucun membre avec le numéro " + idMembre + ".";
            return false;
        }

        // le livre est déjà chez quelqu'un
        if (!livre.EstDisponible)
        {
            Emprunt emprunt = TrouverEmpruntEnCours(livre)!;
            message = $"Erreur : \"{livre.Titre}\" est déjà emprunté par {emprunt.Membre.Nom}.";
            return false;
        }

        emprunts.Add(new Emprunt(livre, membre));
        livre.EstDisponible = false;

        message = $"\"{livre.Titre}\" est maintenant emprunté par {membre.Nom}.";
        return true;
    }

    public bool Retourner(int idLivre, out string message)
    {
        Livre? livre = TrouverLivre(idLivre);
        if (livre == null)
        {
            message = "Erreur : aucun livre avec le numéro " + idLivre + ".";
            return false;
        }

        Emprunt? emprunt = TrouverEmpruntEnCours(livre);
        if (emprunt == null)
        {
            message = $"Erreur : \"{livre.Titre}\" n'est pas emprunté.";
            return false;
        }

        emprunt.Cloturer();
        livre.EstDisponible = true;

        message = $"\"{livre.Titre}\" a été rendu par {emprunt.Membre.Nom}.";
        return true;
    }

    public List<Emprunt> ListerEmpruntsEnCours()
    {
        List<Emprunt> enCours = new List<Emprunt>();
        foreach (Emprunt emprunt in emprunts)
        {
            if (emprunt.EstEnCours())
                enCours.Add(emprunt);
        }
        return enCours;
    }

    private Emprunt? TrouverEmpruntEnCours(Livre livre)
    {
        foreach (Emprunt emprunt in emprunts)
        {
            if (emprunt.Livre == livre && emprunt.EstEnCours())
                return emprunt;
        }
        return null;
    }
}
```
</details>

<details>
<summary>Program.cs</summary>

```csharp
using GestionBibliotheque;

// sinon les accents s'affichent mal dans la console
Console.OutputEncoding = System.Text.Encoding.UTF8;

Bibliotheque biblio = new Bibliotheque();
string message;

// quelques livres et membres de départ pour tester
biblio.AjouterLivre("Le Petit Prince", "Antoine de Saint-Exupéry", 1943, out message);
biblio.AjouterLivre("L'Étranger", "Albert Camus", 1942, out message);
biblio.AjouterLivre("Harry Potter à l'école des sorciers", "J.K. Rowling", 1997, out message);
biblio.AjouterMembre("Alice Martin", out message);
biblio.AjouterMembre("Karim Haddad", out message);

bool quitter = false;

while (!quitter)
{
    Console.WriteLine();
    Console.WriteLine("===== BIBLIOTHÈQUE =====");
    Console.WriteLine("1. Ajouter un livre");
    Console.WriteLine("2. Lister les livres");
    Console.WriteLine("3. Ajouter un membre");
    Console.WriteLine("4. Lister les membres");
    Console.WriteLine("5. Emprunter un livre");
    Console.WriteLine("6. Rendre un livre");
    Console.WriteLine("7. Emprunts en cours");
    Console.WriteLine("0. Quitter");
    Console.Write("Votre choix : ");
    string choix = Console.ReadLine() ?? "";
    Console.WriteLine();

    switch (choix)
    {
        case "1":
            Console.Write("Titre : ");
            string titre = Console.ReadLine() ?? "";
            Console.Write("Auteur : ");
            string auteur = Console.ReadLine() ?? "";
            int annee = LireNombre("Année : ");
            biblio.AjouterLivre(titre, auteur, annee, out message);
            Console.WriteLine(message);
            break;

        case "2":
            foreach (Livre livre in biblio.ListerLivres())
                Console.WriteLine(livre);
            break;

        case "3":
            Console.Write("Nom du membre : ");
            string nom = Console.ReadLine() ?? "";
            biblio.AjouterMembre(nom, out message);
            Console.WriteLine(message);
            break;

        case "4":
            foreach (Membre membre in biblio.ListerMembres())
                Console.WriteLine(membre);
            break;

        case "5":
            int idLivre = LireNombre("Numéro du livre : ");
            int idMembre = LireNombre("Numéro du membre : ");
            biblio.Emprunter(idLivre, idMembre, out message);
            Console.WriteLine(message);
            break;

        case "6":
            int idRendu = LireNombre("Numéro du livre rendu : ");
            biblio.Retourner(idRendu, out message);
            Console.WriteLine(message);
            break;

        case "7":
            List<Emprunt> enCours = biblio.ListerEmpruntsEnCours();
            if (enCours.Count == 0)
                Console.WriteLine("Aucun emprunt en cours.");
            foreach (Emprunt emprunt in enCours)
                Console.WriteLine(emprunt);
            break;

        case "0":
            quitter = true;
            break;

        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}

// redemande tant que ce n'est pas un nombre
// (int.Parse planterait si on tape des lettres, TryParse renvoie juste false)
static int LireNombre(string question)
{
    int nombre;
    Console.Write(question);
    while (!int.TryParse(Console.ReadLine(), out nombre))
    {
        Console.WriteLine("Il faut taper un nombre.");
        Console.Write(question);
    }
    return nombre;
}
```
</details>

---

## Incidents rencontrés

> **Incident 1 — Le programme ne se lance pas (.NET 8 introuvable)**
> **Constat :** au premier `dotnet run`, la compilation passe mais le lancement échoue :
> `You must install or update .NET to run this application.`
> `Framework: 'Microsoft.NETCore.App', version '8.0.0' (x64)`
> `The following frameworks were found: 10.0.14`
> **Cause :** le projet visait .NET 8 (`<TargetFramework>net8.0</TargetFramework>`), mais sur mon PC il n'y a que .NET 10 (SDK 10.0.403, runtime 10.0.14).
> **Résolution :** j'ai mis `net10.0` dans `Bibliotheque.csproj` au lieu d'installer .NET 8. Le programme se lance (capture 01).

📸 *Capture 18 — Erreur au lancement avec net8.0*

![Capture 18 — Erreur au lancement avec net8.0](https://hackmd.io/_uploads/B1F6jWo1Xe.png)

| N° | Problème | Cause | Résolution | État |
|---|---|---|---|---|
| 1 | `You must install or update .NET` au lancement | projet en `net8.0`, seul .NET 10 installé | `TargetFramework` passé à `net10.0` | ✅ |

---

## Limites

- Tout est en mémoire : quand on quitte, ce qui a été ajouté est perdu. Il faudrait sauvegarder dans un fichier.
- On ne peut pas supprimer ou modifier un livre ou un membre (pas demandé).
- Pas de limite d'emprunts par membre et pas de gestion des retards.

---

## Livrables

| Livrable | Où | État |
|---|---|---|
| Code source C# commenté | section « Code source » | ✅ |
| Jeu de tests manuels documenté | section 5 (tableau + sorties + captures 03 à 17) | ✅ |
| Diagramme de classes | section 1 | ✅ |

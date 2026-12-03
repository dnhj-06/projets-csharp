# Projet 4 — Application avec interface graphique simple (Windows Forms)
 
**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications (319)
**Classe :** E1A
**Auteur :** Drilon Nuhija
**Date :** 03.12.2026
**Outils :** C# / .NET 10 (SDK 10.0.403), Windows Forms, VS Code
 
---
 
## Contexte
 
L'application de gestion de stock du projet 3 marche en console : il faut taper des numéros dans un menu, ce qui n'est pas pratique pour quelqu'un qui n'est pas dans l'informatique. J'ai fait une interface graphique en Windows Forms par-dessus, en gardant exactement la même logique (`Produit.cs` et `Stock.cs`) et le même fichier `stock.csv`.
 
### Résumé
 
| Élément | Résultat |
|---|---|
| Technologie | Windows Forms (.NET 10) |
| Écrans | liste + détail (fenêtre principale), ajout (fenêtre séparée) |
| Logique métier | `Produit.cs` et `Stock.cs` du projet 3, **sans aucune modification** |
| Données | `stock.csv` du projet 3, repris tel quel |
| Validation | champs vides et formats invalides signalés sur le champ (icône + bulle) et dans la barre du bas |
| Tests | 21 tests, 21 ✅ |
| Test utilisateur | réalisé avec un ami non informaticien qui a travaillé dans le commerce : 6 tâches réussies, note 5/5 |
 
---
 
## 1. Choisir Windows Forms ou WPF
 
| | Windows Forms | WPF |
|---|---|---|
| Comment on fait l'interface | en C#, ou avec le designer de Visual Studio | en XAML (un langage à part, proche du HTML) + C# |
| Difficulté | simple | plus long à apprendre (XAML, binding) |
| Rendu | classique Windows | plus moderne, plus personnalisable |
 
**J'ai choisi Windows Forms.** Pour une petite appli de gestion avec une liste, quelques champs et des boutons, c'est suffisant. Tout s'écrit en C#, je n'ai pas eu besoin d'apprendre le XAML en plus. J'ai créé l'interface directement dans le code (position et taille de chaque élément), parce que je travaille dans VS Code, qui n'a pas le designer de Visual Studio.
 
---
 
## 2. Concevoir les écrans nécessaires (liste, ajout, détail)
 
| Écran | Où | Contenu |
|---|---|---|
| **Liste** | fenêtre principale, à gauche | tableau (`DataGridView`) : N°, Nom, Prix, Quantité. Un produit à 0 s'affiche en rouge |
| **Détail** | fenêtre principale, à droite | nom, prix et stock du produit sélectionné ; champ quantité + boutons **Entrée** / **Retrait** ; champ prix + bouton **Modifier** ; bouton **Supprimer ce produit**. Grisé si aucun produit n'est sélectionné |
| **Ajout** | petite fenêtre qui s'ouvre avec « Ajouter un produit... » | champs Nom, Prix, Quantité ; boutons **Ajouter** / **Annuler** (Entrée et Échap marchent aussi) |
| Barre de message | en bas de la fenêtre principale | résultat de la dernière action : vert si ça a marché, rouge si non |
 
Plan de la fenêtre principale :
 
```
+------------------------------------------------------------+
| Gestion de stock                                      _ □ X |
+------------------------------+-----------------------------+
| N° | Nom      | Prix | Qté   | Détail du produit           |
|----|----------|------|-----  |  [1] Coca-Cola              |
| 1  | Coca-Cola| 2,50 | 36    |  Prix : 2,50 CHF            |
| 2  | Chips    | 3,20 | 10    |  En stock : 36              |
| 4  | Chewing  | 2,10 | 40    |  Quantité : [   ] Entrée    |
| 5  | Journal  | 3,50 | 0  ←  |                   Retrait   |
|    rouge = stock à 0         |  Nouveau prix : [  ] Modif. |
|                              |  [ Supprimer ce produit ]   |
|                              +-----------------------------+
|                              | [ Ajouter un produit... ]   |
+------------------------------+-----------------------------+
| 4 produit(s) chargé(s) depuis stock.csv.   (vert / rouge)  |
+------------------------------------------------------------+
```
 
```mermaid
flowchart LR
    A["Fenêtre principale<br>liste + détail"] -- "Ajouter un produit..." --> B["Fenêtre Ajout"]
    B -- "Ajouter (saisie OK)" --> A
    B -- "Annuler / Échap" --> A
    A -- "Supprimer" --> C["Confirmation<br>Oui / Non"]
    C --> A
    A -- "erreur du stock" --> D["Boîte<br>Opération refusée"]
    D --> A
```
 
![01_liste_et_detail](https://hackmd.io/_uploads/HJdiaiCk7l.png)

 
![02_ajout_formats_invalides](https://hackmd.io/_uploads/BJpjTi0J7l.png)

 
---
 
## 3. Relier les boutons/actions à la logique métier
 
La logique métier est **celle du projet 3, sans aucun changement** : `Produit.cs` et `Stock.cs` sont copiés tels quels. L'interface ne fait que lire les champs, vérifier qu'ils sont bien remplis, puis appeler la bonne méthode de `Stock`.
 
| Action dans l'interface | Méthode appelée | Ensuite |
|---|---|---|
| Ouverture de la fenêtre | `stock.Charger()` | remplit la liste, message en bas |
| Clic sur une ligne de la liste | `stock.Trouver(id)` | affiche le détail |
| Ajouter (fenêtre d'ajout) | `stock.Ajouter(nom, prix, quantite)` | ferme la fenêtre, sélectionne le nouveau produit |
| Entrée | `stock.Entree(id, quantite)` | met à jour la liste |
| Retrait | `stock.Retrait(id, quantite)` | met à jour la liste, ou boîte « Opération refusée » |
| Modifier (prix) | `stock.ModifierPrix(id, prix)` | met à jour la liste |
| Supprimer ce produit | confirmation, puis `stock.Supprimer(id)` | met à jour la liste |
 
Comme `Stock` sauvegarde `stock.csv` après chaque modification, l'interface n'a rien à faire pour la sauvegarde.
 
**Reprise des données du projet 3.** Au premier lancement, je n'avais pas encore copié `stock.csv` dans le dossier : l'appli a démarré avec un stock vide, sans erreur (capture 03). J'ai ensuite copié le fichier du projet 3 et enlevé la ligne de test cassée. Au lancement suivant, les 4 produits étaient chargés (captures 04 et 01).
 
![03_lancement_sans_fichier](https://hackmd.io/_uploads/Hk836i0yme.png)

 
![04_stock_csv_repris](https://hackmd.io/_uploads/B1i26sA1Qg.png)

 
Opérations faites depuis l'interface :
 
![05_eau_minerale_ajoutee](https://hackmd.io/_uploads/S1z6TjCkXe.png)

 
![06_retrait_ok_20](https://hackmd.io/_uploads/HJLaTiRkme.png)

 
![07_prix_modifie_2_50](https://hackmd.io/_uploads/Bka66o0yQg.png)

 
![08_confirmation_suppression](https://hackmd.io/_uploads/HkfATiAyQe.png)

 
![09_eau_minerale_supprimee](https://hackmd.io/_uploads/SyUApj01Xg.png)

 
![10_journal_a_zero](https://hackmd.io/_uploads/Syc0pjC1Xe.png)

 
![11_stock_csv_apres_interface](https://hackmd.io/_uploads/ryJJAsR1Qe.png)

 
![12_relance_journal_rouge](https://hackmd.io/_uploads/B1SkAjCJmg.png)

 
Le fichier après les tests (capture 11) :
 
```
Id;Nom;Prix;Quantite
1;Coca-Cola;2.50;36
2;Chips paprika;3.20;10
4;Chewing-gum menthe;2.10;40
5;Journal;3.50;0
```
 
---
 
## 4. Valider les saisies utilisateur (champs vides, formats invalides)
 
Les saisies sont vérifiées à deux niveaux :
 
1. **Dans l'interface**, avant d'appeler `Stock` : le format (est-ce un nombre ?) et les champs vides. Le champ en erreur reçoit une **icône rouge** (`ErrorProvider`), et une **bulle** explique quoi corriger quand on passe la souris dessus. Toutes les erreurs de la fenêtre d'ajout sont signalées en même temps, et la fenêtre reste ouverte.
2. **Dans `Stock`** (règles du projet 3) : stock insuffisant, prix négatif, etc. Le refus s'affiche dans une boîte « Opération refusée » et dans la barre du bas.
 
| Champ | Vérification | Message |
|---|---|---|
| Nom (ajout) | pas vide, pas de `;` | `Le nom est obligatoire.` / `Le nom ne doit pas contenir de ;` |
| Prix (ajout, modification) | nombre (point ou virgule), pas négatif | `Prix invalide, exemple : 2.50` |
| Quantité (ajout) | nombre entier, pas négatif | `Quantité invalide, il faut un nombre entier.` |
| Quantité (entrée, retrait) | nombre entier plus grand que 0 | `Il faut un nombre entier plus grand que 0.` |
| Retrait (règle du stock) | pas plus que le stock | `Erreur : stock insuffisant pour … (il en reste …).` |
| Suppression | confirmation Oui / Non | `Supprimer « … » du stock ?` |
 
Pour lire les nombres, j'utilise `TryParse` (fichier `Saisie.cs`) : un texte comme `abc` ne fait pas planter l'appli, il est juste refusé. Le prix accepte la virgule et le point (`1,20` ou `1.20`), comme dans la version console.
 
![13_ajout_champs_vides_prix](https://hackmd.io/_uploads/Sy010oRyQx.png)

 
![14_ajout_champs_vides_quantite](https://hackmd.io/_uploads/B1MgAsR1mg.png)

 
![15_bulle_prix_invalide](https://hackmd.io/_uploads/B1UlAiCk7l.png)

 
![16_bulle_quantite_invalide](https://hackmd.io/_uploads/HkYg0iC1Xl.png)

 
![17_entree_quantite_vide](https://hackmd.io/_uploads/BkkWAsCkQe.png)

 
![18_entree_quantite_vide_bulle](https://hackmd.io/_uploads/BJEW0iC1Xl.png)

 
![19_prix_invalide_abc](https://hackmd.io/_uploads/Bk_WCjCkQg.png)

 
![20_retrait_refuse](https://hackmd.io/_uploads/rk3ZAoAk7l.png)

 
---
 
## 5. Tester l'application avec un utilisateur non technique si possible
 
### Mes tests
 
| N° | Test | Attendu | Obtenu | Capture | |
|---|---|---|---|---|---|
| T01 | Compilation et premier lancement | la fenêtre s'ouvre | fenêtre affichée, 0 erreur de compilation | 03 | ✅ |
| T02 | Lancement sans `stock.csv` | stock vide, pas de plantage | `Pas de fichier stock.csv, on commence avec un stock vide.` | 03 | ✅ |
| T03 | Lancement avec le `stock.csv` du projet 3 | 4 produits | `4 produit(s) chargé(s) depuis stock.csv.` | 01 | ✅ |
| T04 | Clic sur un produit | son détail à droite | `[1] Coca-Cola`, prix, stock | 01 | ✅ |
| T05 | Ajout : prix et quantité vides | refusé, fenêtre reste ouverte | icônes + bulles | 13, 14 | ✅ |
| T06 | Ajout : prix `abc`, quantité `1.5` | refusé | `Prix invalide…` / `Quantité invalide…` | 02, 15, 16 | ✅ |
| T07 | Ajout correct, prix avec une virgule (`1,20`) | n° 6, prix 1,20 | Eau minérale, n° 6, 1,20, 30 | 05 | ✅ |
| T08 | Entrée avec quantité vide | refusé | `Quantité invalide : tapez un nombre entier plus grand que 0.` | 17, 18 | ✅ |
| T09 | Retrait de 100 (stock 30) | refusé par le stock | `Erreur : stock insuffisant pour Eau minérale (il en reste 30).` | 20 | ✅ |
| T10 | Retrait de 10 | 30 → 20 | stock 20 | 06 | ✅ |
| T11 | Nouveau prix `abc` | refusé | icône + `Prix invalide…` | 19 | ✅ |
| T12 | Nouveau prix `2,50` | 1,20 → 2,50 | Prix : 2,50 CHF | 07 | ✅ |
| T13 | Supprimer puis **Non** | produit gardé | l'eau minérale reste dans la liste (vérifié, pas de capture) | — | ✅ |
| T14 | Supprimer puis **Oui** | produit supprimé | `Eau minérale supprimé.` | 08, 09 | ✅ |
| T15 | Retrait de tout le stock du journal | 20 → 0 | `Journal : -20, nouveau stock : 0.` | 10 | ✅ |
| T16 | Sauvegarde depuis l'interface | fichier à jour | `5;Journal;3.50;0`, plus d'eau minérale | 11 | ✅ |
| T17 | Relance | mêmes données | 4 produits chargés, journal à 0 | 12 | ✅ |
| T18 | Produit à 0 | ligne en rouge | journal en rouge | 12 | ✅ |
| T19 | Bulles d'aide sur les champs | message clair | `Prix invalide, exemple : 2.50`, etc. | 15, 16, 18 | ✅ |
| T20 | Boîte d'erreur du stock | message + bouton OK | « Opération refusée » | 20 | ✅ |
| T21 | Confirmation de suppression | Oui / Non | `Supprimer « Eau minérale » du stock ?` | 08 | ✅ |
 
### Retour d'utilisation (test avec un utilisateur)
 
J'ai fait tester l'application à **un ami qui ne fait pas d'informatique et qui a déjà travaillé dans le commerce**, donc quelqu'un qui connaît la gestion d'un stock mais pas les programmes. Je ne lui ai rien expliqué, je lui ai lu les tâches une par une :
 
| N° | Tâche |
|---|---|
| 1 | Combien de paquets de chips il reste ? |
| 2 | Le livreur apporte 24 Coca-Cola, enregistre-les. |
| 3 | Un client achète 2 chewing-gums, enregistre la vente. |
| 4 | Ajoute un nouveau produit : Bonbons, 1 franc 50, 50 pièces. |
| 5 | Le prix du Journal passe à 4 francs. |
| 6 | On ne vend plus le Journal, supprime-le. |
 
**Résultat :** il a réussi les 6 tâches. Je n'ai pas fait de captures pendant ce test ; ce résultat et les réponses ci-dessous viennent de mes notes.
 
| Question | Réponse |
|---|---|
| Sur 5, c'était facile à utiliser ? | **5/5** |
| Qu'est-ce qui n'était pas clair ? | Tout était clair. |
| Qu'est-ce que tu ajouterais ? | Une **barre de recherche**, pour quand il y a trop de produits. |
 
**Ce que j'en retiens :** l'interface est assez simple pour être utilisée sans explication par quelqu'un qui n'est pas informaticien. La remarque sur la recherche est juste : avec 4 produits on voit tout, mais avec un vrai magasin (des centaines de produits), il faudrait une case de recherche par nom au-dessus de la liste. C'est la première amélioration à faire.
 
---
 
## Code source
 
Fichiers de l'interface :
 
| Fichier | Rôle |
|---|---|
| `Program.cs` | démarre l'application et ouvre la fenêtre principale |
| `FormPrincipal.cs` | fenêtre principale : liste, détail, boutons |
| `FormAjout.cs` | fenêtre d'ajout avec la validation des champs |
| `Saisie.cs` | lecture des nombres tapés (prix avec point ou virgule, entiers) |
| `GestionStockGUI.csproj` | projet Windows Forms (`net10.0-windows`, `UseWindowsForms`) |
 
Logique métier, **identique au projet 3** : `Produit.cs`, `Stock.cs`.
 
<details>
<summary>GestionStockGUI.csproj</summary>
 
```xml
<Project Sdk="Microsoft.NET.Sdk">
 
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
 
</Project>
```
</details>
 
<details>
<summary>Program.cs</summary>
 
```csharp
namespace GestionStockGUI;
 
static class Program
{
    // [STAThread] est obligatoire pour une application Windows Forms
    [STAThread]
    static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new FormPrincipal());
    }
}
```
</details>
 
<details>
<summary>FormPrincipal.cs</summary>
 
```csharp
using GestionStock;
 
namespace GestionStockGUI;
 
// Fenêtre principale : la liste des produits à gauche,
// le détail du produit sélectionné à droite.
public class FormPrincipal : Form
{
    // la même classe Stock que dans la version console (projet 3)
    private Stock stock = new Stock("stock.csv");
 
    private DataGridView grille = new DataGridView();
    private GroupBox groupeDetail = new GroupBox();
    private Label lblNom = new Label();
    private Label lblPrix = new Label();
    private Label lblQuantite = new Label();
    private TextBox txtQuantite = new TextBox();
    private Button btnEntree = new Button();
    private Button btnRetrait = new Button();
    private TextBox txtPrix = new TextBox();
    private Button btnPrix = new Button();
    private Button btnSupprimer = new Button();
    private Button btnAjouter = new Button();
    private Label lblStatut = new Label();
    private ErrorProvider erreurs = new ErrorProvider();
 
    public FormPrincipal()
    {
        // la fenêtre s'agrandit si Windows est réglé en 125 % ou 150 %
        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;
 
        Text = "Gestion de stock";
        ClientSize = new Size(800, 440);
        FormBorderStyle = FormBorderStyle.FixedSingle;
        MaximizeBox = false;
        StartPosition = FormStartPosition.CenterScreen;
 
        CreerListe();
        CreerDetail();
 
        btnAjouter.Text = "Ajouter un produit...";
        btnAjouter.Location = new Point(500, 330);
        btnAjouter.Size = new Size(285, 40);
        btnAjouter.Click += BtnAjouter_Click;
        Controls.Add(btnAjouter);
 
        // barre de message en bas de la fenêtre
        lblStatut.Location = new Point(12, 405);
        lblStatut.Size = new Size(775, 25);
        lblStatut.BorderStyle = BorderStyle.FixedSingle;
        lblStatut.TextAlign = ContentAlignment.MiddleLeft;
        Controls.Add(lblStatut);
 
        // chargement du fichier au démarrage, comme dans la version console
        string message = stock.Charger();
        AfficherListe(null);
        AfficherMessage(message, true);
    }
 
    // Écran "liste"
 
    private void CreerListe()
    {
        grille.Location = new Point(12, 12);
        grille.Size = new Size(470, 380);
        grille.ReadOnly = true;
        grille.AllowUserToAddRows = false;
        grille.AllowUserToDeleteRows = false;
        grille.AllowUserToResizeRows = false;
        grille.RowHeadersVisible = false;
        grille.MultiSelect = false;
        grille.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
        grille.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;
 
        grille.Columns.Add("Id", "N°");
        grille.Columns.Add("Nom", "Nom");
        grille.Columns.Add("Prix", "Prix (CHF)");
        grille.Columns.Add("Quantite", "Quantité");
        grille.Columns[0].FillWeight = 15;
        grille.Columns[1].FillWeight = 50;
        grille.Columns[2].FillWeight = 20;
        grille.Columns[3].FillWeight = 20;
 
        grille.SelectionChanged += Grille_SelectionChanged;
        Controls.Add(grille);
    }
 
    // remplit la grille avec le stock, puis sélectionne le produit idASelectionner
    private void AfficherListe(int? idASelectionner)
    {
        grille.Rows.Clear();
        foreach (Produit p in stock.Lister())
        {
            int ligne = grille.Rows.Add(p.Id, p.Nom, p.Prix.ToString("0.00"), p.Quantite);
 
            // stock à 0 en rouge pour le voir tout de suite
            if (p.Quantite == 0)
                grille.Rows[ligne].DefaultCellStyle.ForeColor = Color.Red;
        }
 
        if (idASelectionner != null)
        {
            foreach (DataGridViewRow ligne in grille.Rows)
            {
                if (Convert.ToInt32(ligne.Cells[0].Value) == idASelectionner)
                    grille.CurrentCell = ligne.Cells[0];
            }
        }
 
        AfficherDetail(ProduitSelectionne());
    }
 
    private Produit? ProduitSelectionne()
    {
        if (grille.SelectedRows.Count == 0)
            return null;
 
        int id = Convert.ToInt32(grille.SelectedRows[0].Cells[0].Value);
        return stock.Trouver(id);
    }
 
    private void Grille_SelectionChanged(object? sender, EventArgs e)
    {
        erreurs.Clear();
        AfficherDetail(ProduitSelectionne());
    }
 
    // Écran "détail"
 
    private void CreerDetail()
    {
        groupeDetail.Text = "Détail du produit";
        groupeDetail.Location = new Point(500, 12);
        groupeDetail.Size = new Size(285, 300);
        Controls.Add(groupeDetail);
 
        lblNom.Location = new Point(15, 30);
        lblNom.Size = new Size(255, 22);
        lblNom.Font = new Font(Font.FontFamily, 11, FontStyle.Bold);
        groupeDetail.Controls.Add(lblNom);
 
        lblPrix.Location = new Point(15, 60);
        lblPrix.AutoSize = true;
        groupeDetail.Controls.Add(lblPrix);
 
        lblQuantite.Location = new Point(15, 85);
        lblQuantite.AutoSize = true;
        groupeDetail.Controls.Add(lblQuantite);
 
        // entrée / retrait
        AjouterTexte("Quantité :", 15, 128);
        txtQuantite.Location = new Point(90, 125);
        txtQuantite.Size = new Size(50, 23);
        groupeDetail.Controls.Add(txtQuantite);
 
        btnEntree.Text = "Entrée";
        btnEntree.Location = new Point(150, 123);
        btnEntree.Size = new Size(55, 27);
        btnEntree.Click += BtnEntree_Click;
        groupeDetail.Controls.Add(btnEntree);
 
        btnRetrait.Text = "Retrait";
        btnRetrait.Location = new Point(210, 123);
        btnRetrait.Size = new Size(60, 27);
        btnRetrait.Click += BtnRetrait_Click;
        groupeDetail.Controls.Add(btnRetrait);
 
        // prix
        AjouterTexte("Nouveau prix :", 15, 178);
        txtPrix.Location = new Point(110, 175);
        txtPrix.Size = new Size(60, 23);
        groupeDetail.Controls.Add(txtPrix);
 
        btnPrix.Text = "Modifier";
        btnPrix.Location = new Point(180, 173);
        btnPrix.Size = new Size(90, 27);
        btnPrix.Click += BtnPrix_Click;
        groupeDetail.Controls.Add(btnPrix);
 
        btnSupprimer.Text = "Supprimer ce produit";
        btnSupprimer.Location = new Point(15, 240);
        btnSupprimer.Size = new Size(255, 35);
        btnSupprimer.Click += BtnSupprimer_Click;
        groupeDetail.Controls.Add(btnSupprimer);
    }
 
    private void AjouterTexte(string texte, int x, int y)
    {
        Label lbl = new Label();
        lbl.Text = texte;
        lbl.Location = new Point(x, y);
        lbl.AutoSize = true;
        groupeDetail.Controls.Add(lbl);
    }
 
    private void AfficherDetail(Produit? p)
    {
        txtQuantite.Text = "";
        txtPrix.Text = "";
 
        if (p == null)
        {
            // rien de sélectionné : on grise la partie détail
            groupeDetail.Enabled = false;
            lblNom.Text = "Aucun produit sélectionné";
            lblPrix.Text = "";
            lblQuantite.Text = "";
            return;
        }
 
        groupeDetail.Enabled = true;
        lblNom.Text = "[" + p.Id + "] " + p.Nom;
        lblPrix.Text = "Prix : " + p.Prix.ToString("0.00") + " CHF";
        lblQuantite.Text = "En stock : " + p.Quantite;
    }
 
    // Boutons : on appelle simplement les méthodes de Stock
 
    private void BtnEntree_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        int quantite;
        if (p == null || !LireQuantite(out quantite))
            return;
 
        string message;
        bool ok = stock.Entree(p.Id, quantite, out message);
        Resultat(ok, message, p.Id);
    }
 
    private void BtnRetrait_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        int quantite;
        if (p == null || !LireQuantite(out quantite))
            return;
 
        string message;
        bool ok = stock.Retrait(p.Id, quantite, out message);
        Resultat(ok, message, p.Id);
    }
 
    private void BtnPrix_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null)
            return;
 
        erreurs.Clear();
        decimal prix;
        if (!Saisie.EssayerLirePrix(txtPrix.Text, out prix))
        {
            erreurs.SetError(txtPrix, "Prix invalide, exemple : 2.50");
            AfficherMessage("Prix invalide : tapez un nombre, par exemple 2.50", false);
            return;
        }
 
        string message;
        bool ok = stock.ModifierPrix(p.Id, prix, out message);
        Resultat(ok, message, p.Id);
    }
 
    private void BtnSupprimer_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null)
            return;
 
        // on demande confirmation, une suppression ne peut pas être annulée
        DialogResult reponse = MessageBox.Show(
            "Supprimer « " + p.Nom + " » du stock ?",
            "Confirmation",
            MessageBoxButtons.YesNo,
            MessageBoxIcon.Question);
 
        if (reponse != DialogResult.Yes)
            return;
 
        string message;
        bool ok = stock.Supprimer(p.Id, out message);
        Resultat(ok, message, null);
    }
 
    private void BtnAjouter_Click(object? sender, EventArgs e)
    {
        FormAjout fenetre = new FormAjout(stock);
        if (fenetre.ShowDialog(this) == DialogResult.OK)
        {
            AfficherListe(fenetre.IdAjoute);
            AfficherMessage(fenetre.Message, true);
        }
    }
 
    // Outils
 
    // vérifie le champ quantité avant d'appeler Stock
    private bool LireQuantite(out int quantite)
    {
        erreurs.Clear();
        if (!Saisie.EssayerLireEntier(txtQuantite.Text, out quantite) || quantite <= 0)
        {
            erreurs.SetError(txtQuantite, "Il faut un nombre entier plus grand que 0.");
            AfficherMessage("Quantité invalide : tapez un nombre entier plus grand que 0.", false);
            return false;
        }
        return true;
    }
 
    // après une opération : on met à jour la liste si ça a marché,
    // sinon on affiche l'erreur de Stock dans une boîte de message
    private void Resultat(bool ok, string message, int? id)
    {
        if (ok)
        {
            AfficherListe(id);
            AfficherMessage(message, true);
        }
        else
        {
            AfficherMessage(message, false);
            MessageBox.Show(message, "Opération refusée", MessageBoxButtons.OK, MessageBoxIcon.Warning);
        }
    }
 
    private void AfficherMessage(string texte, bool ok)
    {
        lblStatut.Text = " " + texte;
        lblStatut.ForeColor = ok ? Color.DarkGreen : Color.Firebrick;
    }
}
```
</details>
 
<details>
<summary>FormAjout.cs</summary>
 
```csharp
using GestionStock;
 
namespace GestionStockGUI;
 
// Écran "ajout" : une petite fenêtre qui s'ouvre par-dessus la fenêtre principale.
public class FormAjout : Form
{
    private Stock stock;
 
    private TextBox txtNom = new TextBox();
    private TextBox txtPrix = new TextBox();
    private TextBox txtQuantite = new TextBox();
    private Button btnAjouter = new Button();
    private Button btnAnnuler = new Button();
    private Label lblErreur = new Label();
 
    // affiche une icône rouge à côté du champ qui a un problème
    private ErrorProvider erreurs = new ErrorProvider();
 
    // lus par la fenêtre principale après la fermeture
    public int IdAjoute { get; private set; }
    public string Message { get; private set; } = "";
 
    public FormAjout(Stock stock)
    {
        this.stock = stock;
 
        // la fenêtre s'agrandit si Windows est réglé en 125 % ou 150 %
        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;
 
        Text = "Ajouter un produit";
        ClientSize = new Size(360, 200);
        FormBorderStyle = FormBorderStyle.FixedDialog;
        StartPosition = FormStartPosition.CenterParent;
        MaximizeBox = false;
        MinimizeBox = false;
 
        AjouterLigne("Nom :", txtNom, 20);
        AjouterLigne("Prix (CHF) :", txtPrix, 55);
        AjouterLigne("Quantité :", txtQuantite, 90);
 
        lblErreur.Location = new Point(20, 122);
        lblErreur.Size = new Size(320, 20);
        lblErreur.ForeColor = Color.Firebrick;
        Controls.Add(lblErreur);
 
        btnAjouter.Text = "Ajouter";
        btnAjouter.Location = new Point(120, 150);
        btnAjouter.Size = new Size(100, 30);
        btnAjouter.Click += BtnAjouter_Click;
        Controls.Add(btnAjouter);
 
        btnAnnuler.Text = "Annuler";
        btnAnnuler.Location = new Point(230, 150);
        btnAnnuler.Size = new Size(100, 30);
        btnAnnuler.DialogResult = DialogResult.Cancel; // ferme la fenêtre sans rien faire
        Controls.Add(btnAnnuler);
 
        // Entrée = Ajouter, Échap = Annuler
        AcceptButton = btnAjouter;
        CancelButton = btnAnnuler;
    }
 
    private void AjouterLigne(string texte, TextBox champ, int y)
    {
        Label lbl = new Label();
        lbl.Text = texte;
        lbl.Location = new Point(20, y + 3);
        lbl.AutoSize = true;
        Controls.Add(lbl);
 
        champ.Location = new Point(120, y);
        champ.Size = new Size(200, 23);
        Controls.Add(champ);
    }
 
    private void BtnAjouter_Click(object? sender, EventArgs e)
    {
        erreurs.Clear();
        lblErreur.Text = "";
        bool valide = true;
 
        // on vérifie tous les champs avant d'appeler Stock,
        // pour pouvoir signaler toutes les erreurs d'un coup
        string nom = txtNom.Text.Trim();
        if (nom == "")
        {
            erreurs.SetError(txtNom, "Le nom est obligatoire.");
            valide = false;
        }
        else if (nom.Contains(';'))
        {
            erreurs.SetError(txtNom, "Le nom ne doit pas contenir de ;");
            valide = false;
        }
 
        decimal prix;
        if (!Saisie.EssayerLirePrix(txtPrix.Text, out prix))
        {
            erreurs.SetError(txtPrix, "Prix invalide, exemple : 2.50");
            valide = false;
        }
        else if (prix < 0)
        {
            erreurs.SetError(txtPrix, "Le prix ne peut pas être négatif.");
            valide = false;
        }
 
        int quantite;
        if (!Saisie.EssayerLireEntier(txtQuantite.Text, out quantite))
        {
            erreurs.SetError(txtQuantite, "Quantité invalide, il faut un nombre entier.");
            valide = false;
        }
        else if (quantite < 0)
        {
            erreurs.SetError(txtQuantite, "La quantité ne peut pas être négative.");
            valide = false;
        }
 
        if (!valide)
        {
            lblErreur.Text = "Corrigez les champs marqués d'un point rouge.";
            return; // la fenêtre reste ouverte
        }
 
        string message;
        if (stock.Ajouter(nom, prix, quantite, out message))
        {
            List<Produit> produits = stock.Lister();
            IdAjoute = produits[produits.Count - 1].Id; // le produit ajouté est le dernier
            Message = message;
            DialogResult = DialogResult.OK; // ferme la fenêtre
        }
        else
        {
            lblErreur.Text = message;
        }
    }
}
```
</details>
 
<details>
<summary>Saisie.cs</summary>
 
```csharp
using System.Globalization;
 
namespace GestionStockGUI;
 
// Petites fonctions pour lire ce que l'utilisateur tape dans les champs.
public static class Saisie
{
    // accepte 2.50 et 2,50 (comme dans la version console)
    public static bool EssayerLirePrix(string texte, out decimal prix)
    {
        texte = texte.Trim().Replace(',', '.');
        return decimal.TryParse(texte, NumberStyles.Number, CultureInfo.InvariantCulture, out prix);
    }
 
    public static bool EssayerLireEntier(string texte, out int nombre)
    {
        return int.TryParse(texte.Trim(), out nombre);
    }
}
```
</details>
 
<details>
<summary>Produit.cs (projet 3, sans changement)</summary>
 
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
<summary>Stock.cs (projet 3, sans changement)</summary>
 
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
 
---
 
## Incidents rencontrés
 
Aucun incident technique : l'application a compilé et fonctionné du premier coup. Au premier lancement, `stock.csv` n'était pas encore copié dans le dossier ; ce n'était pas une erreur de l'appli, et ça a permis de vérifier le démarrage sans fichier (T02).
 
---
 
## Limites
 
- Pas de recherche par nom : c'est la remarque du test utilisateur, et ce serait gênant avec beaucoup de produits.
- Windows Forms ne marche que sous Windows.
- La fenêtre a une taille fixe (pas d'agrandissement).
- Pas de bouton pour annuler la dernière action.
- Les lignes du fichier `stock.csv` mal écrites sont ignorées au chargement, mais l'interface ne les montre pas (la version console les affichait dans le terminal) : seul le nombre de lignes ignorées apparaît dans la barre du bas.
 
---
 
## Livrables
 
| Livrable | Où | État |
|---|---|---|
| Code source de l'application graphique | section « Code source » (7 fichiers) | ✅ |
| Captures d'écran de l'interface | captures 01 à 20 (fenêtre principale, ajout, confirmation, erreurs) | ✅ |
| Retour d'utilisation | section 5, « Retour d'utilisation (test avec un utilisateur) » | ✅ |
 

# Helpdesk

Application desktop de **gestion de tickets de support informatique**, développée en **C# Windows Forms (.NET 6)** avec une base **SQL Server**. Elle met en relation trois profils — employés, techniciens et administrateur — autour du cycle de vie d'un ticket : création, prise en charge, suivi, clôture et historique.

Projet académique réalisé dans le cadre d'un EFM (examen de fin de module).

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?logo=dotnet&logoColor=white)
![WinForms](https://img.shields.io/badge/Windows%20Forms-desktop-0078D6?logo=windows&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Express-CC2927?logo=microsoftsqlserver&logoColor=white)

## Fonctionnalités

### Employé
- Connexion avec un compte stocké en base (table `Employe`).
- Création d'un ticket : catégorie, description et priorité (haute, moyenne, basse) ; le ticket est créé au statut « ouvert ».
- Historique de ses tickets, triés par date d'ouverture.
- Tableau de bord avec le nombre de tickets résolus.
- Notifications (ticket pris en charge par un technicien, ticket mis à jour par l'administrateur) avec compteur de non-lus.

### Technicien
- Connexion avec un compte stocké en base (table `Technicien`).
- Liste des tickets qui n'ont encore aucune intervention.
- Prise en charge d'un ticket : création d'une intervention, passage du ticket « en cours » et notification de l'employé.
- Ajout de commentaires, mise à jour du statut, clôture du ticket (statut « fermé » et date de clôture).
- Historique de ses interventions et tableau de bord (tickets résolus).
- Fiche personnelle.

### Administrateur
- Gestion des employés (ajout via la procédure stockée `InsertEmployee`, modification, suppression).
- Gestion des techniciens (ajout, modification, suppression).
- Gestion des tickets (modification, suppression) avec notification de l'employé concerné.
- Recherche/filtrage dans les listes.
- Tableau de bord global : nombre d'employés, de techniciens, de tickets, de tickets ouverts et résolus.

## Stack technique

| Domaine | Technologie |
|---|---|
| Langage | C# |
| Framework | .NET 6 (`net6.0-windows`), Windows Forms |
| Base de données | SQL Server / SQL Server Express |
| Accès aux données | ADO.NET — `System.Data.SqlClient` 4.8.6 |
| Package UI | `MaterialSkin.2` 2.3.1 (référencé dans le projet) |

## Architecture

```
Helpdesk.sln
Helpdesk/
├── Program.cs              # point d'entrée + chaîne de connexion SQL Server
├── Form1.cs                # écran de connexion
├── MainForm.cs             # espace employé
├── TechnicienForm.cs       # espace technicien
├── AdminForm.cs            # espace administrateur
├── UserControls/           # composants employé (création de ticket, historique, notifications…)
├── usercontroltech/        # composants technicien (tickets, interventions, historique, fiche)
├── AdminUserControls/      # composants admin (dashboard, employés, techniciens, tickets)
├── Employe.cs, ticket.cs, Categorie.cs, Classtech.cs, Classtechtick.cs   # classes métier
└── Resources/
```

Chaque espace est une fenêtre principale qui charge des `UserControl` selon le menu sélectionné ; les requêtes SQL paramétrées sont exécutées directement depuis les contrôles via ADO.NET.

Tables utilisées par l'application : `Employe`, `Technicien`, `Ticket`, `Intervention`, `NotificationLog`, `CategorieProbleme`.

## Prérequis

- Windows (application WinForms)
- Visual Studio 2022 ou .NET SDK 6.0+
- SQL Server Express (instance `.\SQLEXPRESS`)
- Une base `helpdesk_db` contenant les tables ci-dessus et la procédure stockée `InsertEmployee`

> Le dépôt ne contient pas de script SQL de création de la base : le schéma doit être recréé à partir des requêtes présentes dans le code.

## Installation et lancement

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/SaadEssfali/Helpdesk.git
   ```
2. Créer la base `helpdesk_db` sur l'instance SQL Server Express locale.
3. Vérifier la chaîne de connexion (authentification Windows) dans `Helpdesk/Program.cs` — elle est aussi dupliquée dans `Helpdesk/usercontroltech/ticketflow.cs` :
   ```
   server=.\SQLEXPRESS;database=helpdesk_db;Integrated Security=true
   ```
4. Ouvrir `Helpdesk.sln` dans Visual Studio, restaurer les paquets NuGet puis lancer le projet `Helpdesk`.

   Ou en ligne de commande :
   ```bash
   dotnet run --project Helpdesk/Helpdesk.csproj
   ```

L'accès administrateur repose sur un identifiant défini directement dans `Form1.cs` ; les comptes employés et techniciens sont lus en base.

## Pistes d'amélioration

- Fournir un script SQL de création de la base (tables, procédure stockée, données de démonstration).
- Hacher les mots de passe et stocker le compte administrateur en base.
- Centraliser la chaîne de connexion (fichier de configuration) et regrouper l'accès aux données dans une couche dédiée.

## Auteur

**Saad Essfali** — [github.com/SaadEssfali](https://github.com/SaadEssfali)

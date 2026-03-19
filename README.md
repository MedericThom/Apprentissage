# GestBanque

Projet d’exercice réalisé en **C# / .NET** dans le cadre d’un apprentissage de la structuration d’une solution avec plusieurs projets.

## Objectif

Ce projet a pour but de mettre en place une solution .NET nommée **GestBanque**, contenant :

- une application console `GestBanque`
- une bibliothèque de classes `Models`
- une référence du projet `Models` vers le projet console `GestBanque`

L’objectif pédagogique est de comprendre :

- la création d’une solution .NET en ligne de commande
- l’organisation de plusieurs projets dans une même solution
- la gestion des références entre projets
- l’ouverture et la vérification de la solution dans Visual Studio
- l’initialisation d’un dépôt Git pour versionner le travail

---

## Technologies utilisées

- **C#**
- **.NET SDK**
- **PowerShell (Windows)**
- **Visual Studio**
- **Git / GitHub**

---

## Structure du projet

```text
GestBanque/
├── GestBanque.sln
├── GestBanque/
│   ├── GestBanque.csproj
│   └── Program.cs
└── Models/
    └── Models.csproj

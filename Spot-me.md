Le Chef d'oeuvre n'est pas un concours de start-up, pas une innovation, pas non plus un produit finis, pas meme un MVP (Minimum Viable Product). C'est un prototype.

# Projet Spot me

Le projet spot me permet de géolocaliser des evenements, des bons plans, des bonnes table pour partager avec une communauté. L'application s'adresse au grand public et qui utilisera majoritairement son telephone portable, cependant l'application sera utilisable avec son ordinateur de bureau.

## Principales fonctionnalités
* Creer un compte (V)
* S'authentifier (A)
* Modifier son mot de passe (S)
* Ajouter des spots (S)
* Modifier des spots (S)
* Supprimer des spots (S)
* Consulter ses propres spots (S)
* Acceder aux spots des autres utilisateurs (S, A, V)
* Ajouter des spots en favoris (S)
* retrouver ses spots favoris (S)

## Acteurs
* Visiteur (prospect) : un futur utilisateur qui n'as pas encore créer de compte
* Anon : un utilisateur enregistré mais pas encore authentifié
* Spotteur (Membre) : un utilisateur authentifié qui partage ses spots

## Divers
* Persona: utilisateur idéal avec son identité, culture, objectifs et frustrations
* benchmark, SWOT, MoSCoW
* Gestion de projet
* A partir du moment ou des fonctionnalité sont détaillées: maquettage, charte graphique (couleurs, iconographie, police de character) 
  * montrer qu'on s'interesse a l'existant

## Conception et modélisation de la base de données

### Dictionnaire de données

#### Entité: Spot
| Attribut | Type | Longueur/Précision | Obligatoire | Exemple |
| --- | --- | --- | --- | --- |
| **Nom** | Texte | 200 | ✅ | Bowling des Dunes |
| Description | Texte | 2000 | ❌ | Super bowling en famille |
| Image | Texte | 41 | ❌ | Lorem-ipsum-dolor-sit-amet.png |
| **Latitude**  | Décimal | 9,6 | ✅ | 48.8575 |
| **Longitude**  | Décimal | 9,6 | ✅ | 2.3514 |

#### Entité: Catégorie
| Attribut | Type | Longueur/Précision | Obligatoire | Exemple |
| --- | --- | --- | --- | --- |
| **Nom** | Texte | 100 | ✅ | Réstaurant, Cinéma, Bar |

### Modele Conceptuel des Donnees (MCD)
<img width="514" alt="Screenshot 2024-07-25 at 14 21 45" src="https://github.com/user-attachments/assets/5669f790-3e7b-447b-8545-16b32d9578c6">

### Modele Logique des Donnees Relationnelle (MLD-R)
<img width="520" alt="Screenshot 2024-07-25 at 14 22 04" src="https://github.com/user-attachments/assets/8566d985-d0aa-4093-bb46-ebf880dcc7e8">

### Modele Physique des Donnees (MPD)
```sql
CREATE TABLE t_categories(
   category_name VARCHAR(100),
   PRIMARY KEY(category_name)
);

CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(60),
   category_name VARCHAR(100),
   CONSTRAINT t_spots_pkey PRIMARY KEY(spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_fkey FOREIGN KEY(category_name) REFERENCES t_categories(category_name)

);
```

## Implémentation de la base de donnée

### Script DDL de mise en place de la base de donnée

```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;

CREATE TABLE t_categories(
   	id_category INT GENERATED ALWAYS AS IDENTITY,
   	category_name VARCHAR(100) NOT NULL,
   	CONSTRAINT t_categories_pkey PRIMARY KEY(id_category),
   	CONSTRAINT t_categories_ukey UNIQUE (category_name)
);

CREATE TABLE t_spots(
	id_spot INT GENERATED ALWAYS AS IDENTITY,
   	spot_name VARCHAR(200),
   	spot_lat DECIMAL(9,6),
   	spot_lng DECIMAL(9,6),
   	spot_desc VARCHAR(2000),
   	spot_img VARCHAR(60),
   	spot_category_id INT,
   	CONSTRAINT t_spots_pkey PRIMARY KEY (id_spot),
    CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng),
    CONSTRAINT t_spots_categories_fkey FOREIGN KEY(spot_category_id) 
    	REFERENCES t_categories(id_category)
);

SELECT * FROM t_spots ts , t_categories; 
```

### Script DML d'initialisation des données

```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng, spot_desc) VALUES
	('celtic clover', 48.86328976481655, 2.3482775111142575, 'un bar a guiness a chatelet'),
	('The 1/3rd coffee bar', 35.70252709088118, 139.77220392300111, 'un bar a tokyo');
```
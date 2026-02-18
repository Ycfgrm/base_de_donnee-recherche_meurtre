# Rapport d'Enquête : SQL Murder Mystery

## 1. Localisation du crime et premiers pas
Pour commencer, j'ai tapé la commande
 ```sql
SELECT * FROM person WHERE city = 'SQL City' AND type = 'murder'
```
 afin de centrer mes recherches :
* **SELECT** est une des commandes les plus importantes de SQL car elle permet de sélectionner une table.
* **\*** permet de dire qu'on veut tout sélectionner.
* **FROM** permet de dire dans quelle table je veux chercher.
* **WHERE city** est un paramètre qui oriente la recherche sur ce que l'on cherche (dans cet exemple, la ville que nous cherchons est SQL City).
* **type = 'murder'** c'est le type (si c'est un meurtre, une attaque, etc.).

Ensuite, j'ai fait la même commande en rajoutant la date qui nous était donnée (le 15 janvier 2018).

Ensuite je suis allé dans la table `crime_scene_report` grâce à la commande 
```sql
SELECT * FROM crime_scene_report
``` 
et j'y ai cherché pareil la ville, ce qui m'a confirmé le meurtre qui a eu lieu à la date dite et qui m'a donné une piste sur 2 témoins.

## 2. Identification des témoins
Pour le **premier témoin**, j'ai cherché toutes les personnes habitant à l'adresse 'Northwestern Dr'. L'information qui nous est donnée est que le premier témoin habite à la dernière maison de cette rue, donc j'en ai déduit que c'était **Morty Schapiro**.

Pour le **deuxième témoin**, j'ai commencé par chercher pareil les gens habitant à "Franklin Ave" mais ça ne trouvait pas car l'adresse est incomplète. Ensuite j'ai cherché juste avec le prénom mais ça ne fonctionnait pas, puis finalement la commande appropriée était :
```sql
SELECT * FROM person WHERE name LIKE '%Annabel%';
```
* **LIKE '%Annabel%'** est pour trouver toutes les personnes qui ont un nom ou prénom qui contient "Annabel" dedans.
J'ai donc trouvé une Annabel qui habitait exactement à la même rue que celle que je cherchais (**Annabel Miller**).

## 3. Vérification des alibis
Ensuite, je suis parti chercher si elle avait un alibI visible :

Tout d'abord, j'ai cherché si elle avait un abonnement à la salle de sport avec la commande
 ```sql 
 SELECT * FROM get_fit_now_member WHERE name = 'Annabel Miller'
 ``` 
 
Elle avait bien un abonnement.

Ensuite j'ai cherché quand est-ce qu'elle y est allée avec la commande

 ```sql 
 SELECT * FROM get_fit_now_check_in WHERE membership_id = '90081'
 ```

 90081 étant l'id d'Annabel : elle y est bien allée mais ce n'est pas la même date. J'ai ensuite fait exactement la même chose pour l'autre témoin et il n'a ni abonnement et n'y est jamais allé.

Pour l'étape suivante, j'ai cherché tous les événements Facebook à la date du 15 janvier 2018. Je pensais que peut-être ça allait m'aider à trouver une information liée au meurtre, mais non.

## 4. Analyse des témoignages (Interviews)
Après, je suis revenu sur Annabel en faisant la commande 
```sql
 SELECT * FROM interview WHERE person_id = '16371'
 ```
 Cela nous donne l'information qu'elle a reconnu le tueur à la salle de sport le **9 janvier**.

Ensuite je suis revenu sur le premier témoin afin de retrouver son id. Ensuite avec son id j'ai tapé la commande 
```sql
SELECT * FROM facebook_event_checkin WHERE person_id = 14887
```
 afin de voir quels événements la personne a participé ainsi que ses posts, cela n'a rien donné de vraiment concluant.

## 5. Recherche du tueur via la salle de sport
Pour avancer mes recherches j'ai ensuite fait 
```sql 
SELECT * FROM get_fit_now_check_in WHERE check_in_date = 20180109
```
 Cette commande veut dire que je cherche tous les gens qui se sont "check-in" à la date du 9 janvier 2018. Cela m'a donné 2 personnes qui sont venues à la même plage horaire que Annabel entre 1600 et 1700.

Ensuite j'ai tapé 
```sql
 SELECT * FROM person WHERE id = '48Z7A'
 ``` 
 mais la commande n'a pas fonctionné car les ID entre "person" et ceux de la salle de sport sont différents. J'ai ensuite fait un **INNER JOIN**, c'est-à-dire joindre les tables afin de trouver les personnes qui étaient à la salle de sport avec cette commande :

```sql
SELECT p.name, ci.check_in_time, ci.check_out_time, m.membership_status
FROM get_fit_now_check_in AS ci
JOIN get_fit_now_member AS m ON ci.membership_id = m.id
JOIN person AS p ON m.person_id = p.id
WHERE ci.check_in_date = 20180109
AND ci.check_in_time <= 1700
AND ci.check_out_time >= 1600
AND p.name != 'Annabel Miller';
```

Dans la première ligne je demande le résultat que je recherche.
**FROM** la table de départ (`AS ci` est un alias, `ci` me permet de ne pas réécrire `get_fit_now_checkin`)

Ensuite on colle la table des membres à celle des checkin, `m` désigne la table des membres (encore un alias)

Ensuite je colle la table des personnes, donc celles avec des vrais identités à la table des membres de la salle de sport.
Ensuite avec **WHERE** ce sont les filtres, je ne veux que les personnes présentes au 9 janvier et présentes entre 1600 et 1700, et on exclut Annabel Miller du coup qu'on connaît déjà.

Ensuite, je suis passé à la recherche des membres gold dans la salle de sport avec :
```sql
SELECT * FROM get_fit_now_member WHERE id LIKE '48Z%' AND membership_status = 'gold';
```
Ce qui m'a donné deux suspects potentiels.

J'ai récupéré son `person_id` (67318) pour trouver son numéro de permis, puis j'ai vérifié sa plaque :
```sql 
SELECT * FROM person WHERE id = 67318;
```
```sql
SELECT * FROM drivers_license WHERE id = 423327;
```

Cela nous confirme que la plaque contient bien **H42W** et donc valide le fait que **Jeremy Bowers** est le tueur.

## Recherche de l'associée 
Une fois le tueur trouvé, nous devions trouver son associé pour cela nous avons fait cette commande : 
```sql
SELECT * FROM interview WHERE person_id = 67318;
```
Ce qui nous a donné des indications sur qui était la personne qui l'a engagée.

Ensuite j'ai cherché des femmes qui correspondaient à la description de Jeremy Bowers via cette commande : 
```SQL
SELECT * FROM drivers_license 
WHERE car_make = 'Tesla' 
AND car_model = 'Model S' 
AND hair_color = 'red';
```

J'en ai trouvé 3, et afin de m'assurer de trouver la bonne j'ai vérifié laquelle était allée 3 fois à l'événement Symphony avec cette commande :

```sql
SELECT * FROM facebook_event_checkin 
WHERE person_id = 99716 
AND event_name = 'SQL Symphony Concert' 
AND date LIKE '201712%';
```
et pour finir je fais cette derniere commande :
```sql 
SELECT * FROM person WHERE id = 99716;
```
Ce qui me prouve que c'est bien miranda 
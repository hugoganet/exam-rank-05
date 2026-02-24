# 🎯 BSQ Dynamic Programming — Explication Visuelle

## **Concept Fondamental**

`dp[i][j]` = **taille du plus grand carré qui SE TERMINE à la position (i, j)**

---

## **Les 3 Cas de Récurrence**

### **1. Si c'est un obstacle :**

```c
dp[i][j] = 0  // Pas de carré possible ici
```

### **2. Si c'est la première ligne ou colonne :**

```c
dp[i][j] = 1  // Un carré de taille 1×1 seulement
```

### **3. Sinon (cas général) :**

```c
dp[i][j] = 1 + min3(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
```

---

## **Pourquoi le `min` Fonctionne ?**

Imagine un carré de taille `k` qui se termine à (i, j).

Pour que ce carré existe, il faut que :

- Le **dessus** (i-1, j) ait aussi un carré ✓
- La **gauche** (i, j-1) ait aussi un carré ✓
- La **diagonale** (i-1, j-1) ait aussi un carré ✓

Le **minimum** des trois te dit : "Quel est le carré le plus petit parmi mes trois voisins ?"

Si tu prends ce minimum et tu ajoutes 1, tu obtiens le plus grand carré possible se terminant ici.

---

## **Exemple 1 : Map 4×4 avec Obstacle**

### **Map initiale :**

```
. . . .
. . . .
. . o .
. . . .
```

(`·` = empty, `o` = obstacle)

### **Table DP après remplissage :**

```
1 1 1 1
1 2 2 2
1 2 0 1
1 2 1 2
```

### **Explication détaillée :**

**Ligne 0 (première ligne) :**

```
dp[0][0] = 1  (première ligne)
dp[0][1] = 1  (première ligne)
dp[0][2] = 1  (première ligne)
dp[0][3] = 1  (première ligne)
```

**Ligne 1 :**

```
dp[1][0] = 1  (première colonne)
dp[1][1] = 1 + min(1, 1, 1) = 2  ✓ Carré 2×2 possible
dp[1][2] = 1 + min(1, 2, 1) = 2
dp[1][3] = 1 + min(1, 2, 1) = 2
```

**Ligne 2 (contient obstacle) :**

```
dp[2][0] = 1  (première colonne)
dp[2][1] = 1 + min(2, 1, 2) = 2
dp[2][2] = 0  (OBSTACLE ! Bloque tout)
dp[2][3] = 1  (obstacle à gauche, donc on repart à 1)
```

**Ligne 3 :**

```
dp[3][0] = 1  (première colonne)
dp[3][1] = 1 + min(2, 1, 1) = 2
dp[3][2] = 1 + min(0, 2, 1) = 1  (obstacle au-dessus)
dp[3][3] = 1 + min(1, 1, 2) = 2
```

### **Résultat :**

Le maximum est `dp[1][2] = 2` → carré 2×2 qui se termine en (1, 2)

**Calcul de la position :**

```
top_x = 1 - 2 + 1 = 0
left_y = 2 - 2 + 1 = 1
```

**Visualisation (X = carré trouvé) :**

```
. X X .
. X X .
. . o .
. . . .
```

---

## **Exemple 2 : Map 3×3 sans Obstacle**

### **Map initiale :**

```
. . .
. . .
. . .
```

### **Table DP :**

```
1 1 1
1 2 2
1 2 3  ← Maximum = 3
```

### **Explication :**

**Pourquoi 3 en dp[2][2] ?**

```
dp[2][2] = 1 + min(dp[1][2], dp[2][1], dp[1][1])
         = 1 + min(2, 2, 2)
         = 1 + 2 = 3
```

**Carré trouvé :**

```
Position :
  top_x = 2 - 3 + 1 = 0
  left_y = 2 - 3 + 1 = 0

Visualisation (c'est le carré entier 3×3) :
X X X
X X X
X X X
```

---

## **Récupération de la Position**

Une fois que tu trouves le maximum `dp[i][j]`, tu dois retrouver le **coin supérieur gauche** du carré :

```c
best.top_x = i - dp[i][j] + 1;
best.left_y = j - dp[i][j] + 1;
```

Tu **remontes en arrière** de la taille du carré depuis la position actuelle (i, j). Le `+1` corrige l'indexing 0-based.

---

## **La Magie du Concept**

Le `min` se **propage** à travers la table DP. Chaque cellule "se souvient" du plus grand carré qui la termine. Quand tu atteindres une cellule, tu sais immédiatement si tu peux étendre un carré d'un cran de plus.

**C'est pour ça que l'algo fonctionne en O(hauteur × largeur)** — une seule passe ! 🎯

---

## **Complexité**

| Aspect | Valeur |
|--------|--------|
| **Temps** | O(h × w) |
| **Espace** | O(h × w) pour la table DP |

---

# 🔧 Architecture — Pointeurs et Structures

## **Pourquoi Passer un Pointeur de Pointeur en Parsing ?**

### **Parsing = Modification de la Structure**

Dans `parse_header()` et `parse_map_lines()`, tu passes `t_map **map` parce que tu **modifies le contenu** de la structure :

```c
int parse_header(char *line, t_map **map)
{
    (*map)->empty = line[len - 4];      // ← Tu MODIFIES
    (*map)->obstacle = line[len - 3];   // ← Tu MODIFIES
    (*map)->declared_lines = num;       // ← Tu MODIFIES
}
```

Tu as besoin du **pointeur de pointeur** parce que tu dois accéder à la structure **via le pointeur passé de main()**.

### **Utils et BSQ = Lecture Seulement**

Dans `solve_bsq_dp()`, `apply_square()`, `print_map()`, tu passes `t_map *map` parce que tu **lis ET modifies localement** :

```c
t_square solve_bsq_dp(t_map *map)  // Un simple pointeur suffit
{
    int height = map->declared_lines;  // ← Tu LIS
    // ...
}
```

Tu n'as pas besoin de modifier les **champs de la structure elle-même** (tu modifies les **cellules** via `map->lines[i][j]`, mais pas `map->empty`, etc.).

**Résumé :**

| Fonction | Passe | Pourquoi ? |
|----------|-------|-----------|
| `parse_header(t_map **map)` | `**` | Modifie les **champs** : `empty`, `full`, `declared_lines` |
| `solve_bsq_dp(t_map *map)` | `*` | Lit les champs, modifie le **contenu** de `lines[][]` |
| `apply_square(t_map *map)` | `*` | Modifie uniquement les **cellules** `map->lines[x][y]` |

---

## **Pourquoi Passer une Structure et un Pointeur ?**

### **`t_map *map` = Pointeur**

`t_map` est une **grande structure** :

```c
typedef struct s_map
{
    char **lines;           // ← Pointeur vers tableau 2D potentiellement ÉNORME
    int declared_lines;
    int line_length;
    char empty, obstacle, full;
}
```

Si tu passais `t_map map` par valeur, tu **copierais toute la structure** sur la pile. C'est inefficace et coûteux en mémoire.

**Donc tu passes un pointeur** pour référencer la structure existante sans la copier.

### **`t_square sq` = Structure (pas pointeur)**

`t_square` est une **petite structure** :

```c
typedef struct s_square
{
    int size;
    int top_x;
    int left_y;
}
```

Elle ne contient que **3 entiers** (12 bytes sur 64-bit). C'est très léger.

De plus, tu n'as **pas besoin de la modifier** dans `apply_square()`, tu la **lis seulement**.

**Donc tu la passes par valeur** — c'est plus simple et la copie est négligeable.

### **La Règle 42**

> *Passe par pointeur les **grandes structures** ou quand tu les **modifies**. Passe par valeur les **petites structures** immuables.*

```c
void apply_square(t_map *map, t_square sq)  // Big → pointer, Small → value
```

C'est efficace ET lisible. ✅

---

# 📦 Allocation Mémoire — Tableau de Pointeurs

## **Comprendre `calloc(declared_lines, sizeof(*(*map)->lines))`**

Cette ligne est souvent confuse. Décortiquons-la :

```c
(*map)->lines = calloc((*map)->declared_lines, sizeof(*(*map)->lines));
```

### **Qu'est-ce que `(*map)->lines` ?**

Dans la structure `t_map` :

```c
typedef struct s_map
{
    char **lines;  // ← Ceci est un pointeur de pointeur
}
```

**`(*map)->lines` est de type `char **`** — c'est un pointeur vers un tableau de pointeurs.

### **Que fait `sizeof(*(*map)->lines)` ?**

En dérérençant une fois :
- `*(*map)->lines` → type `char *` (un pointeur simple)
- `sizeof(*(*map)->lines)` → **taille d'un pointeur** = généralement **8 bytes** (sur 64-bit)

### **Ce qu'on alloue réellement**

```c
calloc(4, 8)  // Si declared_lines = 4
```

On alloue **un tableau de 4 pointeurs**, pas un "tableau 2D" !

**Schéma mémoire :**

```
(*map)->lines (adresse: 0x1000)
┌──────────┐
│ ptr[0] ──┼──→ "..o..o..."  (string 1)
├──────────┤
│ ptr[1] ──┼──→ "..o......"  (string 2)
├──────────┤
│ ptr[2] ──┼──→ ".o......."  (string 3)
├──────────┤
│ ptr[3] ──┼──→ "........."  (string 4)
└──────────┘
  32 bytes total (4 × 8 bytes par pointeur)
```

### **Puis dans la boucle :**

```c
while ((n_read = getline(&line, &len, file)) != -1)
{
    if (line[n_read - 1] == '\n')
        line[--n_read] = '\0';
    (*map)->lines[i] = strdup(line);  // Chaque pointeur reçoit l'adresse d'une string
    i++;
}
```

Chaque élément du tableau reçoit l'adresse d'une string :

```
(*map)->lines[0] → "..o..o..."
(*map)->lines[1] → "..o......"
(*map)->lines[2] → ".o......."
(*map)->lines[3] → "........."
```

### **Le point clé**

Tu n'alloues **pas un vrai tableau 2D** comme `char lines[4][9]`.

Tu alloues un **tableau de pointeurs** (`char *lines[4]`) où chaque pointeur pointe vers une string de longueur variable.

C'est plus flexible et c'est la norme en C pour gérer des "lignes" de tailles différentes. ✅

**Pourquoi `sizeof(*(*map)->lines)` et pas juste `sizeof(char*)`?**

Parce que si tu changes le type de `lines` plus tard (ex: `int **lines`), le `sizeof` s'adapte automatiquement. C'est la technique 42 pour l'**auto-correction** du code. 💡

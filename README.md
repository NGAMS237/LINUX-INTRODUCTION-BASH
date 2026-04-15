# LINUX-INTRODUCTION-BASH
PREMIER SCRIPT BASH


# 📘 Introduction à Bash (Linux)

## 📌 Description
Ce projet présente une introduction complète au scripting Bash sous Linux, incluant les notions essentielles pour débuter et progresser en administration système.

Ce README couvre :
- exécution des commandes
- variables et paramètres
- interaction utilisateur
- création de scripts
- bonnes pratiques + notions essentielles supplémentaires

---

## 🎯 Objectifs

- Comprendre le fonctionnement du shell Bash  
- Automatiser des tâches simples  
- Créer des scripts interactifs  
- Utiliser des variables et paramètres  
- Se préparer à des scripts plus avancés  

---

## ⚙️ 1. Exécution des commandes

### Séquentielle

```bash
cd /tmp ; pwd ; echo bonjour ; cd ; pwd
```

👉 Exécute plusieurs commandes dans l’ordre.

---

## 🛑 Arrêter un programme

```bash
CTRL + C
```

---

## 💬 2. Commentaires

```bash
# Ceci est un commentaire
```

---

## 📦 3. Variables

```bash
nom="serveur1"
echo $nom
```

---

## 🔢 4. Paramètres

```bash
set a b c
echo $1 $2 $3
```

| Variable | Description |
|---------|------------|
| `$1 $2` | paramètres |
| `$#` | nombre |
| `$0` | nom script |

---

## 🖥️ 5. echo

```bash
echo -e "Ligne1\nLigne2"
echo -e "Nom\tPrénom"
```

---

## 🎨 Couleurs

```bash
echo -e "\e[32mTexte Vert\e[0m"
```

---

## 📜 6. Script Bash

```bash
#!/bin/bash

echo "Hello World"
```

### Rendre exécutable

```bash
chmod +x script.sh
./script.sh
```

---

## ⌨️ 7. read

```bash
read -p "Nom : " nom
echo "Bonjour $nom"
```

### Options utiles

```bash
read -s -p "Password : " pass
read -n 1 -p "Continuer (y/n) : " rep
```

---

# ⭐ NOTIONS ESSENTIELLES (AJOUT IMPORTANT)

## 🔀 8. Conditions (if)

```bash
if [ $x -eq 10 ]; then
    echo "x vaut 10"
else
    echo "x différent de 10"
fi
```

---

## 🔁 9. Boucles

### for

```bash
for i in 1 2 3
do
    echo $i
done
```

### while

```bash
i=1
while [ $i -le 3 ]
do
    echo $i
    i=$((i+1))
done
```

---

## 🧮 10. Calculs

```bash
x=5
y=3
echo $((x + y))
```

---

## 📂 11. Tests fichiers

```bash
if [ -f fichier.txt ]; then
    echo "Existe"
fi
```

| Test | Signification |
|-----|--------------|
| `-f` | fichier |
| `-d` | dossier |
| `-r` | lisible |
| `-w` | modifiable |

---

## 🔗 12. Redirections

```bash
echo "test" > file.txt
echo "ajout" >> file.txt
cat file.txt
```

---

## 🔌 13. Pipes (important)

```bash
cat file.txt | grep "root"
```

👉 Combine commandes

---

## ⚠️ 14. Pièges fréquents

- oublier `$`  
- oublier chmod +x  
- espaces dans conditions `[ ]`  
- oublier `#!/bin/bash`  

---

## ✅ 15. Bonnes pratiques

- commenter  
- tester  
- nommer variables clairement  
- structurer scripts  

---

## 🚀 16. Compétences développées

- scripting Bash  
- automatisation  
- manipulation Linux  
- logique programmation  

---

## 💡 Conclusion

Bash est indispensable pour :
- administration système  
- automatisation  
- cybersécurité  

---

## 📌 Auteur

Formation en administration systèmes & réseaux

# RUNTRACK 5 — PHP/Apache phpinfo

**Date :** 18 mars 2026  
**Contexte :** La Plateforme, Phase 03, apprentissage Docker  
**Objectif :** Créer un Dockerfile custom pour afficher phpinfo() via Apache

---

## Exercice

Créer une image Docker personnalisée avec PHP et Apache, affichant les informations du serveur via `phpinfo()`.

---

## Fichiers créés

### index.php

```php
<?php phpinfo(); ?>
```

Simple fichier PHP affichant toutes les informations de configuration PHP/Apache.

---

### Dockerfile

```dockerfile
FROM php:8.3-apache
COPY index.php /var/www/html/
EXPOSE 80
```

**Explication ligne par ligne :**

- `FROM php:8.3-apache` — Image de base officielle PHP 8.3 avec Apache intégré
- `COPY index.php /var/www/html/` — Copie le fichier PHP dans le répertoire web d'Apache
- `EXPOSE 80` — Indique que le container écoute sur le port 80 (documentation)

---

## Étapes réalisées

### 1. Création des fichiers

**Commandes :**
```bash
echo "<?php phpinfo(); ?>" > index.php
```

```bash
cat > Dockerfile << 'EOF'
FROM php:8.3-apache
COPY index.php /var/www/html/
EXPOSE 80
EOF
```

**Résultat :** 2 fichiers créés (index.php + Dockerfile).

---

### 2. Build de l'image

```bash
docker build -t runtrack5-phpinfo:v1 .
```

**Capture :** [01-build-phpinfo-image.png](images/01-build-phpinfo-image.png)

**Résultat :** Image `runtrack5-phpinfo:v1` créée (~500MB avec PHP 8.3 + Apache).

---

### 3. Run du container

```bash
docker run --rm -d -p 8080:80 --name phpinfo-test runtrack5-phpinfo:v1
```

**Captures :**
- [02-run-phpinfo-terminal.png](images/02-run-phpinfo-terminal.png) — Terminal
- [03-phpinfo-browser.png](images/03-phpinfo-browser.png) — Navigateur

**Résultat :** Page phpinfo accessible sur http://localhost:8080

---

## Commandes essentielles

**Build image custom :**
```bash
docker build -t nom-image:version .
```

**Run avec préfixe runtrack :**
```bash
docker build -t runtrack5-phpinfo:v1 .
```

**Run container :**
```bash
docker run --rm -d -p 8080:80 --name phpinfo-test runtrack5-phpinfo:v1
```

**Stop container :**
```bash
docker stop phpinfo-test
```

---

## Concepts appris

**1. Dockerfile custom**
- Créer sa propre image à partir d'une image de base
- Utiliser `FROM` pour choisir l'image de départ
- `COPY` pour injecter fichiers locaux dans l'image
- `EXPOSE` pour documenter les ports

**2. Image officielle php:8.3-apache**
- Contient PHP 8.3 + Apache préconfiguré
- Port 80 par défaut
- DocumentRoot : `/var/www/html/`

**3. Préfixe runtrack**
- Nommer images temporaires avec préfixe clair
- `runtrack5-phpinfo:v1` vs `phpinfo:v1` (générique)
- Facilite identification et cleanup

**4. phpinfo()**
- Fonction PHP affichant configuration complète
- Version PHP, modules chargés, variables serveur
- Utile pour diagnostic environnement

---

## Résultat final

✅ Fichier `index.php` créé (1 ligne PHP)  
✅ `Dockerfile` créé (3 instructions)  
✅ Image `runtrack5-phpinfo:v1` buildée  
✅ Container lancé sur port 8080  
✅ Page phpinfo accessible dans navigateur  
✅ Première image Docker custom créée avec succès

---

**Repo GitHub :** https://github.com/stephane-nawrat-lpltfrm/docker-runtrack5

# DVWA Pentest Lab

## Introduction

L'objectif de ce lab était de me familiariser avec les différentes attaques possibles sur une application web vulnérable. J'ai voulu explorer concrètement comment ces attaques fonctionnent — injection SQL, XSS, brute force — avant d'apprendre à les identifier quand elles se produisent sur un vrai système. La deuxième partie du lab consistait justement à capturer ces attaques avec Wireshark pour comprendre ce qu'elles génèrent au niveau réseau.

---

## Environnement

- **OS :** Kali Linux (VirtualBox)
- **Outils :** Docker, Wireshark, Hydra, Dirb, Burp Suite

```bash
sudo apt update
docker pull vulnerables/web-dvwa
docker run -d -p 80:80 vulnerables/web-dvwa
```

Accès à l'application sur `http://localhost/login.php`. Niveau de sécurité configuré sur **Low** pour débuter.

---

## 1. Reconnaissance — Énumération de répertoires (Dirb)

```bash
dirb http://localhost/ /usr/share/dirb/wordlists/common.txt
```

Ce qui m'a frappé c'est la facilité avec laquelle Dirb teste des centaines de pages automatiquement. Les codes de réponse HTTP disent tout : 200 c'est accessible, 403 c'est bloqué mais existe, 404 n'existe pas. Des pages "cachées" comme `/config/` ou `phpinfo.php` apparaissent immédiatement — une vraie mine d'informations pour un attaquant avant même de commencer à exploiter quoi que ce soit.

---

## 2. Brute Force (Hydra)

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt localhost http-post-form "/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"
```

Résultat : `admin:password` trouvé en quelques secondes.

Ce qui est marquant c'est d'observer ça en direct dans Wireshark. On voit les requêtes POST défiler à toute vitesse — chaque ligne correspond à une tentative. Aucun mécanisme de protection ne bloque l'attaque : pas de délai, pas de verrouillage de compte. Un formulaire sans protection est cassable en quelques secondes.

---

## 3. Injection SQL (Manuel)

**Test initial :**
```sql
1' OR '1'='1
```
Tous les utilisateurs s'affichent d'un coup. La requête SQL n'est pas protégée.

**Extraction des mots de passe :**
```sql
1' UNION SELECT user, password FROM users-- -
```
Résultat : les mots de passe hashés en MD5 apparaissent pour chaque utilisateur.

Ce qui m'a marqué c'est de voir à quel point une seule ligne suffit pour accéder à toute la base. Le hash MD5 donne une fausse impression de sécurité — il se cracke facilement avec un outil comme CrackStation ou hashcat.

---

## 4. XSS Réfléchi et Stocké

**Payload utilisé dans les deux cas :**
```html
<script>alert('XSS')</script>
```

**Reflected XSS** — le script s'exécute uniquement quand l'utilisateur interagit avec un lien forgé. Il faut que la victime clique.
**Stored XSS** — le script est sauvegardé en base de données et s'exécute automatiquement dès que la page se charge, pour tous les visiteurs. C'est ce qui le rend bien plus dangereux : aucune interaction de la victime n'est nécessaire. Un seul payload compromet tous les utilisateurs qui visitent la page.

---

## 5. Conclusion

Ce lab m'a surtout frappé par la simplicité avec laquelle on peut compromettre une application mal sécurisée. Avec quelques lignes, un attaquant peut accéder à toute la base de données, récupérer les identifiants, atteindre la page admin — et il existe encore beaucoup d'autres vecteurs d'attaque possibles.

Ce qui est intéressant c'est que ces mêmes attaques sont identifiables avec les bons outils. Wireshark montre les requêtes malveillantes en temps réel, les patterns sont reconnaissables. Comprendre comment on attaque, c'est comprendre comment on défend.

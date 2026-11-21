# Rapport de troubleshooting DNS

- **Auteur :** Maxime Derick
- **Date :** 21/11/2026
- **Usage IA**: Qwen2.5-3B-Instruct (usage à la rédaction, la reformulation, et la mise en page markdown)

---

# Fichier n° 1

## 1. Constat initial

Dans cette première configuration, les clients reçoivent correctement une adresse IP via le serveur DHCP, ainsi que l'adresse IP du résolveur DNS.

Pour effectuer mes premiers tests, je me suis uniquement servi de la machine **Atelier**.

Cependant, malgré une configuration DHCP qui semble fonctionner correctement, il m'est impossible d'accéder au domaine `woodytoys.lab`.

J'ai donc commencé à analyser le problème afin d'identifier son origine.

## 2. Vérification de la connectivité avec la commande `ping`

Dans un premier temps, je vérifie que les machines sont bien accessibles sur le réseau à l'aide de la commande `ping`.

![Résultat de la commande ping](https://github.com/user-attachments/assets/8f9fc4f0-538b-424d-9eb8-05a928dceaf0)

La machine répond correctement aux requêtes ICMP. Je peux donc écarter, dans un premier temps, un problème de connectivité réseau entre le client et le serveur DNS.

Je passe ensuite à la vérification du service DNS.

## 3. Analyse des réponses DNS avec `nslookup`

Afin de comprendre précisément le comportement du serveur DNS, j'utilise la commande `nslookup` pour interroger le domaine concerné :

```bash
nslookup woodytoys.lab
```

J'obtiens alors le message d'erreur suivant :

![Résultat de la commande nslookup](https://github.com/user-attachments/assets/ab21cda9-b76e-4dbb-b4ae-59097badeb74)

Cette erreur indique que le serveur DNS reçoit bien la requête, mais refuse de la traiter en raison de restrictions concernant la récursion DNS.

Cela m'oriente vers un problème de configuration des autorisations d'accès au service DNS.

## 4. Confirmation de l'hypothèse

Afin de confirmer cette hypothèse, j'inspecte le fichier de configuration suivant :

```bash
/etc/bind/named.conf
```

![Extrait du fichier named.conf](https://github.com/user-attachments/assets/51ee9b97-1dcb-48fc-a75f-cd41ed85e9b1)

Après inspection de la directive `allow-recursion`, je constate que le réseau `192.168.0.0/24` n'est pas présent dans la liste des réseaux autorisés à effectuer des requêtes récursives.

Cela explique pourquoi les clients du réseau ne peuvent pas effectuer correctement leurs requêtes DNS.

je change la valeur par 192.168.0.0/24. Une fois cela je retente un ping ```www.woodytoys.lab```

![Résultat après changement de fichier](https://github.com/user-attachments/assets/ed7d8f7f-4351-418c-b8fb-0e6716cf5797)


## 5. Conclusion

Le problème ne semble pas provenir du serveur DHCP, puisque les clients reçoivent correctement leur configuration réseau, ni d'un problème de connectivité IP.

L'origine du problème se situe au niveau de la configuration du serveur DNS : le réseau `192.168.0.0/24` n'est pas autorisé à effectuer des requêtes récursives.

Il faudra donc adapter la directive `allow-recursion` afin d'autoriser les clients du réseau concerné à interroger le serveur DNS.

---

# Fichier n° 2

## 1. Constat initial

Pour cette deuxième configuration, je reprends la même démarche de troubleshooting que précédemment.

Mon objectif est de vérifier successivement :
- La connectivité entre les différentes machines.
- Le comportement du résolveur lors d'une requête DNS.
- Les échanges DNS entre le résolveur et le serveur faisant autorité pour la zone `woodytoys.lab`.

## 2. Vérification de la connectivité avec la commande `ping`

Je commence par vérifier si le résolveur DNS est accessible depuis ma machine cliente.

![Résultat de la commande ping](https://github.com/user-attachments/assets/c62b8cf0-0e92-41af-b03c-05b8d76041eb)

Le résolveur répond correctement aux requêtes ICMP. La connectivité réseau semble donc fonctionnelle.

Je peux passer à l'étape suivante.

## 3. Analyse des réponses DNS avec `nslookup`

Comme pour le fichier précédent, je réalise une requête DNS à l'aide de la commande `nslookup` sur le domaine `woodytoys.lab`.

```bash
nslookup www.woodytoys.lab
```

![Résultat de la commande nslookup](https://github.com/user-attachments/assets/0751fd78-ce58-4885-803f-88313d3f68b3)

Je constate que la requête arrive bien jusqu'au résolveur DNS, mais que celui-ci ne parvient pas à retourner l'enregistrement demandé.

Cela m'amène à suspecter un problème de communication entre le résolveur DNS (`192.168.0.2`) et le serveur faisant autorité pour la zone DNS (`192.168.0.3`).

## 4. Analyse des échanges DNS avec Wireshark

Afin d'approfondir mon diagnostic, je décide d'utiliser Wireshark pour observer les échanges réseau lors de l'exécution de la commande :

```bash
nslookup woodytoys.lab
```

En analysant les paquets, je constate que le résolveur DNS `192.168.0.2` ne semble jamais communiquer avec le serveur faisant autorité `192.168.0.3`.

Cette observation est particulièrement intéressante : le résolveur ne semble donc même pas tenter de récupérer les informations DNS auprès du serveur faisant autorité.

![Analyse des paquets DNS dans Wireshark](https://github.com/user-attachments/assets/ab905df2-30bc-4ab9-a12a-4bce7862db1a)

En examinant ensuite le paquet de réponse envoyé au client, je constate que le résolveur indique ne pas disposer de l'enregistrement demandé.

![Réponse DNS envoyée au client](https://github.com/user-attachments/assets/efca5978-5a67-48a1-a252-716e4366a0bc)

Une question se pose alors : pourquoi le résolveur ne communique-t-il jamais avec le serveur faisant autorité ?

Plusieurs hypothèses sont envisageables :
- Le serveur faisant autorité refuse les connexions provenant du résolveur.
- Le service BIND n'écoute pas sur l'interface réseau appropriée.
- Une règle de pare-feu bloque les communications DNS.

Je décide de commencer par vérifier l'accessibilité du serveur faisant autorité.

## 5. Vérification de la connectivité avec le serveur faisant autorité

Je réalise un test `ping` vers le serveur faisant autorité, dont l'adresse IP est `192.168.0.3`.

![Résultat du ping vers le serveur faisant autorité](https://github.com/user-attachments/assets/6a1d8511-2919-46b9-ae0e-d055adc72877)

Le serveur répond correctement aux requêtes ICMP.

La connectivité IP étant fonctionnelle, je décide de vérifier directement la configuration du service BIND sur cette machine.

## 6. Vérification de l'hypothèse

Je commence par inspecter le fichier de configuration suivant sur le serveur faisant autorité :

```bash
/etc/bind/named.conf
```

![Extrait du fichier named.conf](https://github.com/user-attachments/assets/be3da1cd-20ae-4c93-a1db-c3d7c03165be)

En examinant la configuration, je remarque que le service BIND est configuré pour écouter uniquement sur l'interface de loopback (`127.0.0.1`).

Cela signifie que le service DNS n'est pas accessible depuis les autres machines du réseau via son interface réseau.

J'identifie donc une erreur de configuration au niveau de la directive `listen-on`.

Pour corriger ce problème, je remplace la valeur `127.0.0.1` par `any` afin que BIND puisse écouter sur toutes les interfaces réseau.

Après avoir appliqué la modification et redémarré le service BIND, je réalise un nouveau test en essayant de résoudre le nom de domaine :

```bash
ping www.woodytoys.lab
```

![Résultat du test après correction](https://github.com/user-attachments/assets/787547c7-3590-4047-97e3-e51a4e41f9db)

Le nom de domaine est désormais résolu correctement.

## 7. Conclusion

Contrairement au premier fichier, le problème ne provenait pas des autorisations de récursion du résolveur DNS, mais de la configuration du serveur faisant autorité.

En effet, le service BIND était configuré pour écouter uniquement sur l'interface de loopback (`127.0.0.1`), empêchant ainsi les autres machines du réseau de communiquer avec lui.

La modification de la directive `listen-on` a permis de rendre le service DNS accessible depuis le réseau.

Cette seconde analyse m'a permis de constater qu'un serveur peut être parfaitement accessible au niveau IP tout en ayant un service réseau inaccessible à cause d'une mauvaise configuration de ses interfaces d'écoute.
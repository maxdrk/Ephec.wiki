# Rapport de troubleshooting DNS

- **Auteur :** Maxime Derick
- **Date :** 21/11/2026

---

## 1. Constat initial – Fichier n° 1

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

![Résultat de la commande nslookup](https://github.com/user-attachments/assets/41985e15-a89d-4175-b52b-bee65855c1e6)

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

## 5. Conclusion

Le problème ne semble pas provenir du serveur DHCP, puisque les clients reçoivent correctement leur configuration réseau, ni d'un problème de connectivité IP.

L'origine du problème se situe au niveau de la configuration du serveur DNS : le réseau `192.168.0.0/24` n'est pas autorisé à effectuer des requêtes récursives.

Il faudra donc adapter la directive `allow-recursion` afin d'autoriser les clients du réseau concerné à interroger le serveur DNS.
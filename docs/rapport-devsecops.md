# Rapport DevSecOps — Projet PDS Azure AKS

**Date des scans :** 27 décembre 2026
**Périmètre :** `aks-devsecops-pds`, `aks-tools`, `azure-aks-project-pds`

## 1. Synthèse

Un pipeline DevSecOps réutilisable est en place dans le dépôt `aks-devsecops-pds`. Il analyse les configurations Terraform/Kubernetes et les fichiers à la recherche de secrets. Le dépôt `aks-tools` lui transmet également le digest exact de l’image frontend déployée afin d’en analyser les vulnérabilités.

Les scans sont **non bloquants** : ils affichent les constats sans faire échouer le pipeline. Un statut GitHub Actions « Success » confirme que le scan s’est terminé, pas que les constats sont absents ou corrigés.

## 2. Contrôles automatisés

- Workflow partagé : `.github/workflows/security-config-scan.yml`.
- Appels depuis les dépôts projet sur pull request, push vers `main` et lancement manuel.
- Appels du workflow central épinglés par SHA.
- Contrôles Trivy :
  - configurations Terraform et Kubernetes (`config`) ;
  - recherche de secrets dans les fichiers du dépôt (`fs`, scanner `secret`) ;
  - vulnérabilités OS et bibliothèques de l’image, pour `aks-tools` seulement (`image`, scanner `vuln`).
- Résultats consultables dans les logs des jobs GitHub Actions.

## 3. Résultats

### 3.1 Configurations de `aks-tools`

Le premier scan a relevé **15 constats** (3 High, 5 Medium, 7 Low). Après les durcissements compatibles du Deployment, le scan suivant en a relevé **8** (1 High, 4 Medium, 3 Low, aucun Critical).

Le Deployment utilise l’image frontend épinglée à son digest, `seccompProfile: RuntimeDefault`, désactive l’escalade de privilèges et supprime toutes les capacités sauf `NET_BIND_SERVICE`, nécessaire au port 80.

Les constats restants portent notamment sur l’exécution non-root, le système de fichiers racine en lecture seule, l’UID/GID, le port 80, le namespace `default` et le registre de l’image. Plusieurs règles peuvent concerner le même paramètre.

### 3.2 Vulnérabilités de l’image frontend

Le scan porte sur le digest déployé :

`mahaghariani/frontend@sha256:cb30973f5025dcd20dcb4f7088278b4d7bd7d079939f0abd4ccff73672a29125`

Trivy relève **19 constats : 9 High, 7 Medium, 3 Low et aucun Critical**.

Les constats concernent principalement BusyBox et ses sous-paquets (`busybox`, `busybox-binsh`, `ssl_client`), ainsi que `zlib`. Des correctifs sont indiqués pour plusieurs versions : BusyBox jusqu’à `1.37.0-r35` et zlib `1.4-r0`. Le constat BusyBox `CVE-2025-60876` n’indique pas de version corrigée dans ce rapport. Les mêmes CVE BusyBox apparaissent sur plusieurs sous-paquets, ce qui explique une partie du nombre total.

**Exécution GitHub Actions :** [scan d’image et de configuration de `aks-tools`](https://github.com/maha-ghariani/aks-tools/actions/runs/52161882694)

### 3.3 Infrastructure de `azure-aks-project-pds`

Trivy relève **6 constats de configuration** : 1 Critical, 2 High, 1 Medium et 2 Low.

- **Critical — AZU-0041 :** aucune restriction d’IP déclarée pour l’accès à l’API AKS.
- **High — AZU-0042 :** RBAC non détecté dans la configuration analysée.
- **High — AZU-0043 :** politique réseau Kubernetes non détectée.
- **Medium — AZU-0040 :** journalisation via l’agent OMS non détectée.
- **Low — AZU-0066 :** extension Azure Policy non activée.
- **Low — AZU-0067 :** identifiant de jeu de chiffrement des disques non configuré.

La variable `private_cluster_enabled` vaut `false`. Ces constats portent sur la configuration Terraform analysée ; ils ne prouvent pas l’état actuel d’un cluster, qui peut être arrêté ou détruit. L’accès réseau public ne signifie pas, à lui seul, que l’API est dépourvue d’authentification.

**Exécution GitHub Actions :** [scan de configuration de `azure-aks-project-pds`](https://github.com/maha-ghariani/azure-aks-project-pds/actions/runs/52161743817)

### 3.4 Secrets

L’étape de scan des secrets s’est exécutée dans les deux dépôts projet. Aucun constat de secret n’apparaît dans les sorties consultées. Ce contrôle porte sur les fichiers analysés lors de ces exécutions, pas sur tout l’historique Git, les secrets GitHub ou les systèmes externes.

## 4. Décisions et état de remédiation

- Aucune modification Terraform n’a été faite. Les constats AKS, dont AZU-0041, sont **reportés** conformément au périmètre retenu.
- Le Deployment conserve l’image `v1` épinglée à son digest et le port 80.
- Une image Nginx non-root `v2` n’a pas été construite ou publiée : le moteur Docker local rencontrait une erreur de snapshots. Aucun déploiement AKS n’a été effectué.
- Les vulnérabilités de l’image `v1` sont maintenant détectées automatiquement ; elles ne sont pas encore corrigées. Les correctifs BusyBox/zlib nécessiteraient de reconstruire et publier une image, puis de rescanner et de mettre à jour le digest du Deployment après validation.
- Les workflows restent non bloquants pendant le triage de la baseline.

## 5. Conclusion et suites

Le projet automatise désormais les scans de configuration et de secrets des deux dépôts projet et le scan des vulnérabilités de l’image frontend déployée. La détection et le triage sont en place ; plusieurs risques restent ouverts, et la phase ne doit pas être présentée comme une remédiation complète.

Suites recommandées :

1. préparer, tester et publier une image frontend mise à jour afin de corriger les vulnérabilités disposant d’un correctif ;
2. rescanner cette image et mettre à jour le digest du Deployment uniquement après validation ;
3. conserver les constats d’infrastructure reportés comme risques connus, ou les réexaminer si le périmètre change ;
4. envisager ultérieurement un scan des dépendances applicatives et des seuils bloquants après traitement des constats prioritaires.

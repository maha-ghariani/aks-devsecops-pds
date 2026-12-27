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

Le scan GitHub Actions du 27 décembre 2026 a d’abord relevé **4 constats** dans `app-deployment.yaml` : 3 Low (UID/GID inférieurs à 10000 et namespace `default`) et 1 Medium (registre Docker Hub non classé comme registre de confiance par la règle Trivy). Après correction, le scan suivant rapporte **0 misconfiguration** pour tous les fichiers analysés.

Les corrections sont publiées : UID/GID 10001, namespace `pds` pour le Deployment, le Service et la route HTTP, et référence à l’ACR existant. Le Gateway autorise les routes des namespaces. Le scan Trivy local et le dernier scan GitHub Actions rapportent **0 misconfiguration**. `kubectl apply --dry-run=client` accepte les quatre ressources.

**Exécution GitHub Actions après correction :** [scan de configuration, secrets et image de `aks-tools`](https://github.com/maha-ghariani/aks-tools/actions/runs/52166933207)

### 3.2 Vulnérabilités de l’image frontend

Le scan initial de l’image `v1` a relevé 19 constats : 9 High, 7 Medium, 3 Low et aucun Critical. Ils concernaient surtout BusyBox et zlib.

Une nouvelle image `v2` a été construite avec une configuration Nginx non-root et une mise à niveau des paquets Alpine. Elle a été testée localement en lecture seule, sans capacités Linux, et a répondu HTTP 200. Elle a été publiée sur Docker Hub et copiée dans l’ACR existant ; les deux références ont le même digest :

`sha256:f2a3e11438c5f3fa58fa85181aa9ae8e30d08aff25be0e074315eeb762d557d9`

Trivy a détecté **0 vulnérabilité OS** sur ce digest dans l’exécution GitHub Actions après correction et lors du scan local. Le workflow scanne la copie Docker Hub publique ; le manifeste Kubernetes utilise la copie ACR de même digest. Aucun fichier de dépendances applicatives n’a été trouvé dans l’image finale par ce scan. La commande `npm ci` du stage de build a néanmoins signalé 22 résultats d’audit npm (1 Low, 7 Moderate, 12 High, 2 Critical) ; ils nécessitent un triage distinct et ne sont pas inclus dans le résultat Trivy de l’image finale.

Référence utilisée par le scan GitHub Actions : `mahaghariani/frontend@sha256:f2a3e11438c5f3fa58fa85181aa9ae8e30d08aff25be0e074315eeb762d557d9`. Le manifeste de déploiement préparé pointe vers la copie ACR de même digest.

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
- L’image `v2` est publiée sur Docker Hub et dans l’ACR Premium déjà existant, sans création ni modification de ressource Azure.
- Les manifests Kubernetes utilisant l’ACR et le digest validé ont été poussés ; le scan GitHub Actions final rapporte zéro misconfiguration et zéro vulnérabilité OS de l’image.
- Aucun déploiement AKS n’a été effectué ; le cluster utilise toujours l’ancienne configuration jusqu’à application explicite des manifests.
- L’audit npm reste à examiner séparément.
- Les workflows restent non bloquants : un futur constat ne fera pas échouer automatiquement le pipeline.

## 5. Conclusion et suites

Le scan de configuration `aks-tools` et le scan des vulnérabilités OS de l’image frontend sont propres après correction. La remédiation des dépendances npm et les constats Terraform AKS reportés restent des sujets distincts ; aucun déploiement AKS n’a été effectué.

Suites recommandées :

1. décider si l’image `v2` doit maintenant être déployée sur AKS ; les manifests ont été validés mais pas appliqués ;
2. examiner et traiter les résultats de l’audit npm du stage de build ;
3. conserver les constats Terraform reportés comme risques connus, ou les réexaminer si le périmètre change.

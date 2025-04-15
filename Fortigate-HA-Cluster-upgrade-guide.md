# Mise à niveau d'un cluster FortiGate HA

## Introduction

Ce document décrit la procédure recommandée pour mettre à niveau le firmware d'un cluster High Availability (HA) FortiGate. Suivre une procédure structurée est crucial pour minimiser les interruptions de service et assurer une transition fluide vers la nouvelle version. Cette procédure est basée sur les bonnes pratiques Fortinet.

**Portée :** Cette procédure s'applique principalement aux clusters FortiGate en mode Actif-Passif (A-P). Des considérations supplémentaires peuvent être nécessaires pour les clusters Actif-Actif (A-A).

**Objectif :** Mettre à niveau les deux membres du cluster vers une version de firmware cible avec un minimum d'impact sur le trafic réseau.

## Prérequis

Avant de commencer la mise à niveau, assurez-vous que les conditions suivantes sont remplies :

1.  **Contrat de support FortiCare valide :** Nécessaire pour télécharger les images de firmware et accéder au support technique.
2.  **Image(s) de firmware cible(s) :** Téléchargez la version de firmware souhaitée depuis le [portail de support Fortinet](https://support.fortinet.com/).
3.  **Chemin de mise à niveau (Upgrade Path) :** **TRÈS IMPORTANT !** Vérifiez **impérativement** le chemin de mise à niveau recommandé par Fortinet entre votre version actuelle et la version cible. Utilisez l'outil "Upgrade Path Tool" disponible sur le portail de support. Plusieurs mises à niveau intermédiaires peuvent être nécessaires. Téléchargez toutes les images requises.
4.  **Notes de version (Release Notes) :** Lisez attentivement les notes de version pour la version cible et pour toutes les versions intermédiaires. Elles contiennent des informations cruciales sur les nouvelles fonctionnalités, les problèmes connus, les changements de comportement, les problèmes résolus et les éventuelles limitations de compatibilité matérielle ou logicielle.
5.  **Sauvegarde de la configuration ACTUELLE :** Effectuez une sauvegarde complète de la configuration de **chaque** membre du cluster.
6.  **Accès console :** Prévoyez un accès physique ou via console série à chaque boîtier FortiGate. Ceci est essentiel en cas de perte d'accès réseau (GUI/SSH) pendant la mise à niveau.
7.  **Fenêtre de maintenance :** Planifiez et communiquez une fenêtre de maintenance approuvée. Bien que la procédure vise à minimiser l'interruption, des coupures brèves (lors du basculement HA) sont inévitables.
8.  **Compréhension du cluster HA :** Connaître le mode HA (A-P, A-A), les priorités des membres, les paramètres d'override, et les interfaces de heartbeat.

## Étapes Pré-Mise à Niveau (Checklist)

Ces actions doivent être réalisées **avant** la fenêtre de maintenance ou au tout début de celle-ci.

* [ ] **Télécharger les firmwares :** Assurez-vous d'avoir téléchargé la version cible et toutes les versions intermédiaires nécessaires selon le chemin de mise à niveau.
* [ ] **Vérifier le chemin de mise à niveau :** Confirmez à nouveau le chemin via l'outil Fortinet.
* [ ] **Lire les Release Notes :** Prenez connaissance des points importants pour chaque version du chemin.
* [ ] **Sauvegarder la Configuration :**
    * Via la GUI : Système -> Configuration -> Sauvegarder.
    * Via la CLI (sur chaque membre) :
        ```bash
        execute backup config management-station <nom_fichier> <ip_tftp>
        # ou
        execute backup config usb <nom_fichier>
        ```
    * **Important :** Sauvegardez depuis l'unité Active ET l'unité Passive.
* [ ] **Capturer l'état actuel du cluster :**
    * **Monitoring :** Faites des captures d'écran ou notez les métriques clés de votre système de supervision (utilisation CPU/Mémoire, nombre de sessions, latence, état des interfaces critiques).
    * **État HA :** Exécutez et sauvegardez la sortie des commandes suivantes (sur l'unité Active) :
        ```bash
        get system status
        get system ha status
        diagnose sys ha checksum cluster
        ```
    * **Tunnels VPN :** Listez les tunnels actifs et leur état :
        ```bash
        get vpn ipsec tunnel summary
        diagnose vpn ike gateway list
        diagnose vpn ssl statistics
        ```
    * **Table de routage :**
        ```bash
        get router info routing-table all
        get router info6 routing-table all
        ```
    * **Sessions et performance :**
        ```bash
        diagnose sys session stat
        get system performance status
        ```
    * **Services critiques :** Vérifiez l'état de tout autre service essentiel (SD-WAN, etc.).
* [ ] **Informer les parties prenantes :** Rappelez le début de la fenêtre de maintenance.
* [ ] **Préparer le plan de retour arrière (Rollback) :** Ayez à disposition l'image de firmware de la version *actuelle* et la sauvegarde de configuration associée.
* [ ] **Préparer les outils :** Ayez un client TFTP/FTP prêt, un câble console, et un outil de comparaison de fichiers (comme WinMerge, Beyond Compare, ou `diff`) disponible.

## Procédure de Mise à Niveau (Cluster Actif-Passif)

La méthode standard consiste à mettre à niveau l'unité passive en premier.

1.  **Identifier l'unité Passive (Slave) :**
    * Connectez-vous à l'unité Active en CLI.
    * Exécutez `get system ha status`. Repérez l'unité avec le rôle `Slave` ou `Secondary`. Notez son numéro de série.

2.  **Désactiver la synchronisation des sessions (Recommandé) :**
    * Pour éviter des problèmes potentiels liés à la synchronisation de sessions entre différentes versions de firmware, il est recommandé de désactiver temporairement le `session-pickup`.
    * Sur l'unité Active en CLI :
        ```bash
        config system ha
            set session-pickup disable
        end
        ```
    * **Note :** Cela provoquera la réinitialisation des sessions lors du basculement HA. Si le maintien absolu des sessions est critique, vous pouvez omettre cette étape, mais soyez conscient du risque accru.

3.  **Mettre à niveau l'unité Passive :**
    * Connectez-vous directement à l'interface de gestion de l'unité **Passive** (GUI ou CLI). *Ne pas passer par l'IP virtuelle du cluster*.
    * **Via GUI :** Allez dans Système -> Firmware -> Télécharger et Mettre à niveau. Sélectionnez le fichier de firmware approprié (le premier du chemin de mise à niveau si plusieurs étapes).
    * **Via CLI :** Utilisez une commande comme `execute restore image tftp <nom_image> <ip_serveur_tftp>` ou via USB.
    * **Attendre :** Laissez l'unité redémarrer complètement. Cela peut prendre plusieurs minutes. Surveillez via la console si possible.
    * **Vérifier :** Une fois redémarrée, connectez-vous à nouveau à l'unité Passive et vérifiez la nouvelle version avec `get system status`.

4.  **Vérifier l'état HA post-mise à niveau Passive :**
    * Sur l'unité **Active** (toujours sur l'ancienne version), exécutez `get system ha status`. Vous devriez voir une différence de version entre les membres.
    * Exécutez `diagnose sys ha checksum cluster`. Les checksums *ne doivent pas* correspondre à ce stade.

5.  **Provoquer un basculement HA (Failover) :**
    * Le but est de rendre l'unité *mise à niveau* (actuellement Passive) Active.
    * **Méthode préférée (depuis l'unité Active actuelle) :**
        ```bash
        execute ha failover set <serial_number_passive_upgraded>
        # Exemple: execute ha failover set FGVM08TM21000002
        ```
        *Ou* vous pouvez forcer un redémarrage de l'unité Active actuelle :
        ```bash
        execute reboot
        ```
    * **Surveiller :** Le trafic doit basculer vers l'unité maintenant Active (celle avec le nouveau firmware). Il y aura une courte interruption du trafic pendant le basculement.

6.  **Vérifier le basculement :**
    * Testez la connectivité réseau de base.
    * Connectez-vous à la nouvelle unité **Active** (celle qui a été mise à niveau).
    * Exécutez `get system ha status` pour confirmer qu'elle est bien Active et que l'autre est Passive.
    * Vérifiez que le trafic est bien géré par cette unité (logs, compteurs de session).

7.  **Mettre à niveau l'unité (maintenant) Passive :**
    * Connectez-vous directement à l'interface de gestion de l'unité **Passive** (celle qui tourne encore sur l'ancienne version).
    * Suivez la même procédure de mise à niveau que pour la première unité (Étape 3).
    * **Attendre :** Laissez l'unité redémarrer complètement.

8.  **Vérifier l'état final du cluster :**
    * Une fois la deuxième unité redémarrée, attendez quelques minutes que le cluster se stabilise et se synchronise.
    * Connectez-vous à l'unité **Active**.
    * Exécutez `get system status` (vérifiez la version).
    * Exécutez `get system ha status`. Les deux unités doivent être sur la même nouvelle version et le cluster doit être synchronisé (`in sync`).
    * Exécutez `diagnose sys ha checksum cluster`. Les checksums doivent maintenant correspondre.

9.  **Réactiver la synchronisation des sessions (si désactivée à l'étape 2) :**
    * Sur l'unité Active en CLI :
        ```bash
        config system ha
            set session-pickup enable
        end
        ```

10. **Répéter si nécessaire (Chemin de mise à niveau multi-étapes) :**
    * Si votre chemin de mise à niveau comporte plusieurs versions intermédiaires, répétez les étapes 3 à 9 pour chaque version du chemin, en commençant toujours par l'unité passive actuelle.

## Étapes Post-Mise à Niveau (Validation)

Une fois les deux unités sur la version cible et le cluster synchronisé :

* [ ] **Vérifier l'état HA :**
    * `get system ha status` (vérifier rôles, synchronisation, versions).
    * `diagnose sys ha checksum cluster` (vérifier concordance).
* [ ] **Vérifier l'état système :** `get system status` sur les deux unités (uptime, version).
* [ ] **Valider la connectivité :** Testez l'accès à Internet, aux ressources internes, et entre les différents segments réseau passant par le FortiGate.
* [ ] **Vérifier les services critiques :**
    * **Tunnels VPN :** Assurez-vous que les tunnels IPsec et SSL VPN sont remontés et fonctionnels. Testez le passage du trafic.
        ```bash
        get vpn ipsec tunnel summary
        diagnose vpn ike gateway list
        diagnose vpn ssl statistics
        ```
    * **Routage :** Vérifiez que les routes attendues sont présentes.
        ```bash
        get router info routing-table all
        ```
    * **Politiques Firewall/NAT :** Confirmez que le trafic est traité correctement selon les politiques. Vérifiez les logs.
    * **Autres fonctionnalités :** Contrôlez le bon fonctionnement de la SD-WAN, des profils de sécurité, de l'authentification, etc.
* [ ] **Surveiller la performance :**
    * Comparez l'utilisation CPU/Mémoire (`get system performance status`) et le nombre de sessions (`diagnose sys session stat`) avec les mesures prises avant la mise à niveau. Recherchez toute anomalie.
* [ ] **Examiner les logs système :** Recherchez des erreurs ou des avertissements inhabituels dans les logs d'événements système (`get system events`).
* [ ] **Sauvegarder la NOUVELLE Configuration :** Une fois que vous êtes satisfait de la stabilité, effectuez une nouvelle sauvegarde de la configuration sur la version mise à jour.
* [ ] **Comparer les configurations (Recommandé) :**
    * Téléchargez la nouvelle configuration (CLI: `execute backup config ...`).
    * Utilisez un outil comme WinMerge ou `diff` pour comparer la sauvegarde *pré-mise à niveau* avec la sauvegarde *post-mise à niveau*.
    * Analysez les différences. Certaines modifications sont normales (valeurs par défaut, ajout de nouvelles sections). Concentrez-vous sur les changements inattendus dans vos politiques, routes, objets, interfaces, VPN, etc. Cela peut aider à identifier des problèmes subtils introduits par la mise à niveau.
* [ ] **Mettre à jour la supervision :** Vérifiez que votre système de monitoring interroge correctement le cluster et que les alertes sont pertinentes.
* [ ] **Informer les parties prenantes :** Annoncez la fin de la maintenance.

## Troubleshooting (Dépannage)

Quelques problèmes courants et pistes de résolution :

* **Problèmes de synchronisation HA (`HA unsynchronized`) :**
    * Vérifiez la connectivité physique et logique des interfaces de heartbeat (`config system ha`).
    * Vérifiez le MTU sur les interfaces de heartbeat.
    * Utilisez `diagnose sys ha checksum cluster` pour voir si les checksums diffèrent.
    * Utilisez `diagnose sys ha checksum show <nom_objet_config>` (ex: `diagnose sys ha checksum show firewall policy`) pour identifier les parties de la configuration qui diffèrent.
    * Forcez une synchronisation depuis l'unité Active : `execute ha synchronize start`.
    * Assurez-vous que `ha-mgmt-status` est activé sur les interfaces de management dédiées si utilisées.
* **Échec du basculement (Failover) :**
    * Vérifiez la connectivité du heartbeat.
    * Contrôlez les paramètres `priority` et `override` dans `config system ha`. Si `override` est activé, l'unité avec la priorité la plus élevée (valeur numérique la plus grande) tentera toujours de devenir Active.
* **Problèmes de connectivité après mise à niveau :**
    * Vérifiez les routes (`get router info routing-table all`).
    * Examinez les politiques Firewall et NAT. Des changements de syntaxe ou de comportement entre versions peuvent affecter les règles.
    * Utilisez les outils de debug FortiGate (`diagnose debug flow`, `diagnose sniffer packet`) pour tracer le trafic problématique. **Attention :** Le debug peut impacter les performances.
    * Consultez les Release Notes pour des changements connus impactant le flux de trafic.
* **L'unité ne redémarre pas ou est instable :**
    * **Accès console indispensable.** Observez les messages de démarrage.
    * Essayez de démarrer avec une configuration usine (peut nécessiter une procédure spécifique selon le modèle).
    * Envisagez une récupération TFTP du firmware si l'unité ne démarre pas correctement (voir documentation Fortinet spécifique à votre modèle).
    * Préparez-vous à utiliser le plan de retour arrière (Rollback).
* **Perte/Modification de configuration :**
    * Comparez les sauvegardes pré/post mise à niveau avec WinMerge/diff.
    * Les Release Notes peuvent indiquer des conversions de configuration ou des commandes obsolètes/modifiées. Des ajustements manuels peuvent être nécessaires.
* **Perte d'accès GUI/SSH :**
    * Utilisez l'accès console.
    * Vérifiez la configuration des interfaces (`show system interface <nom_interface>`).
    * Vérifiez les `trusted hosts` pour l'administration (`show system admin`).

## Commandes Utiles pendant la Procédure

* `get system status`: Version firmware, numéro de série, heure système, mode HA.
* `get system ha status`: État détaillé du cluster, rôles, synchronisation, priorités, checksums globaux, versions des membres.
* `diagnose sys ha status`: Informations HA encore plus détaillées.
* `diagnose sys ha checksum cluster`: Comparaison rapide des checksums de configuration entre membres.
* `diagnose sys ha checksum show <objet>`: Affiche les checksums pour une partie spécifique de la configuration (utile si `cluster` montre une désynchronisation).
* `get system performance status`: Charge CPU, utilisation mémoire, utilisation disque.
* `diagnose sys session list`: Lister les sessions actives (filtrer avec `| grep <ip>`).
* `diagnose sys session clear`: Effacer toutes les sessions (peut résoudre certains problèmes temporaires, mais interrompt les connexions).
* `diagnose debug flow filter ...`: Définir des filtres pour le debug de flux.
* `diagnose debug flow show console enable`: Afficher la sortie du debug flow sur la console.
* `diagnose debug enable`: Activer le debug (à utiliser avec `diagnose debug flow`). **Désactiver avec `diagnose debug disable` dès que possible.**
* `execute ping <destination>`: Test de connectivité depuis le FortiGate.
* `execute traceroute <destination>`: Traceroute depuis le FortiGate.
* `get system events`: Consulter les logs système récents.
* `execute ha manage <serial_number>`: Se connecter en CLI à l'autre membre du cluster depuis l'unité active.
* `execute ha failover set <serial_number>`: Forcer le basculement vers l'unité spécifiée.
* `execute ha synchronize start`: Forcer une synchronisation de la configuration depuis l'unité Active vers la Passive.

## Notes Importantes et Bonnes Pratiques

* **Toujours vérifier le chemin de mise à niveau et lire les Release Notes.** C'est l'étape la plus critique pour éviter les problèmes.
* **Toujours sauvegarder la configuration** avant toute modification majeure.
* Effectuez les mises à niveau pendant des **fenêtres de maintenance planifiées et communiquées**.
* Si possible, **testez la procédure de mise à niveau dans un environnement de laboratoire** reproduisant votre configuration de production.
* Comprenez bien votre configuration HA, notamment les **paramètres d'override**.
* Assurez-vous d'avoir un **accès console fiable** avant de commencer.
* Mettez à niveau **l'unité passive en premier**.
* **Surveillez attentivement** le système pendant et après la mise à niveau.
* Ayez un **plan de retour arrière** clair et les fichiers nécessaires (firmware actuel + configuration).
* Pour les clusters **Actif-Actif**, la planification est encore plus critique car les deux unités traitent activement du trafic. La procédure générale reste similaire (mettre à niveau une unité, basculer le trafic, mettre à niveau l'autre), mais l'impact potentiel et les vérifications doivent être plus approfondis.

---

*Clause de non-responsabilité : Ce document est un guide général. Les étapes exactes peuvent varier légèrement en fonction de votre modèle de FortiGate, de votre version de FortiOS et de votre configuration spécifique. Référez-vous toujours à la documentation officielle de Fortinet pour votre matériel et logiciel.*
# Setup de CIS conformity Network
## Installation
Un bash d'installation est disponible, afin d'installer les requirements et packages nécessaire.  
Pour cela:  
Lancer la commande `sudo bash install.sh`  
Celle ci prendra en compte les requirements du fichier `requirements.txt` et mettra à jour ce qu'il est nécessaire pour ce programme.

## ressources: JSON des appareils selon les versions
Les JSON sont à ajouté dans le dossier `ressources`
### Récuperer les informations du PDF
Profile Applicability : C'est le niveau de criticité (Level) indiqué dans le PDF. Ce sera le level dans le JSON.  
Description : Le texte explicatif de la recommandation.  
Audit : La commande à exécuter pour vérifier la configuration, qui deviendra check_command.  
Valeur Attendue : Ce que la commande doit retourner si la configuration est correcte, qui deviendra check_expected_output.  
Remediation : La commande à exécuter pour corriger la configuration, qui deviendra set_command.  

Créer le JSON pour les Points et Sous-Points:
exemple:
```
{
  "2.1": {
    "description": "Global Service Rules",
    "2.1.1": {
      "description": "Setup SSH",
      "2.1.1.1": {
        "description": "Configure Prerequisites for the SSH Service",
        "check_command": "show run | incl ssh",
        "check_expected_output": "ip ssh version 2",
        "set_command": "ip ssh version 2",
        "level": 1
      }
    }
  }
}
```
### Valeurs Variables Précises
Ces valeurs sont totalement variables, ce qui signifie qu'elles peuvent prendre n'importe quelle valeur en fonction du contexte d'utilisation, comme un nom d'utilisateur ou une adresse IP.  
Elles sont représentées par des chevrons (< >).  
Exemple : `<username>, <ip_address>.`  
```
{
  "set_command": "username <username> privilege 1"
}
```

### Valeurs Variables Prédéfinies
Ces valeurs ne peuvent pas être complètement aléatoires; elles doivent correspondre à un ensemble spécifique de valeurs prédéfinies. Par exemple, le nom d'une interface réseau qui doit être choisi parmi une liste d'interfaces disponibles.  

Elles sont représentées par des accolades ({ }).  
Exemple : `{interface_name}, {vty_acl_number}.`  
```
{
  "set_command": "interface {interface_name}\nshutdown"
}
```

### Choix de Valeur parmi Plusieurs Options
Dans certains cas, le PDF CIS peut proposer plusieurs options valides pour une configuration. Vous devez représenter ce choix dans le JSON pour indiquer que l'utilisateur peut sélectionner parmi plusieurs valeurs.  

Utilisez le symbole | pour séparer les options possibles.  
Exemple : `{method1 | method2}, {default | aaa_list_name}.`  
```
{
  "set_command": "aaa authentication login {default | aaa_list_name} local"
}
```

### Gestion des Crochets []
Les crochets [] dans les commandes du PDF CIS indiquent généralement des éléments optionnels ou une plage de valeurs possibles.  
Les crochets [] sont conservés pour indiquer que la partie de la commande est optionnelle ou qu'elle peut être remplie selon les besoins.  
Exemple : `{line-number} [ending-line-number]` indique que l'utilisateur peut spécifier un numéro de ligne ou une plage de lignes.  
```
{
  "set_command": "line vty {line-number} [ending-line-number]\nlogin authentication {default | aaa_list_name}\nexit"
}
```
## Inventaire
L'inventaire des appareils est géré avec Ansible, c'est pourquoi il se trouve dans le fichier `/etc/ansible/hosts`  
exemple:  
```
[switchs]
ip

[switchs:vars]
ansible_connection=ssh
ansible_ssh_common_args='-o KexAlgorithms=+diffie-hellman-group14-sha1'
ansible_user=username
ansible_password=mot de passe ssh
ansible_connection=network_cli
ansible_network_os=ios de l'appareil
ansible_port=port de connexion
ansible_become=yes
ansible_become_method=enable
ansible_become_pass=mot de passe enable
```
## Lancement et options
lancer le programme avec en commande `--help` ou `-h` pour voir les options disponibles.  
Les options sont:  
`-d, --daemon` :  
Description : Exécuter le service en arrière-plan.  
Usage : Cette option permet de lancer le script en mode "daemon", c'est-à-dire qu'il sera exécuté en arrière-plan de manière continue. Ce mode est souvent utilisé avec des outils de gestion de tâches comme crontab pour automatiser l'exécution à intervalles réguliers. Le script continue de fonctionner en arrière-plan, surveillant ou exécutant des tâches spécifiques sans intervention manuelle.  

`-n, --now` :  
Description : Lancer le script immédiatement.  
Usage : Utilisez cette option pour exécuter immédiatement les tâches définies par le script. Lorsque cette option est activée, le script s'exécute immédiatement sans attendre. De plus, si demandé, cette option permet d'ignorer les valeurs par défaut et d'utiliser les valeurs spécifiées ou calculées au moment de l'exécution.  

`-sv, --set-value` :  
Description : Sauvegarder les valeurs par défaut.  
Usage : Cette option est utilisée pour enregistrer ou sauvegarder les valeurs par défaut dans une configuration persistante. Cela peut être utile pour définir des configurations standard qui seront utilisées lors des exécutions futures du script, en évitant de devoir les redéfinir à chaque fois.  

`-ar, --auto-resolve` :  
Description : AutoResolve sans demande de confirmation.  
Usage : Lorsque cette option est activée, le script résout automatiquement les problèmes ou applique les configurations nécessaires sans demander de confirmation à l'utilisateur. C'est pratique pour les exécutions automatisées où une intervention humaine n'est pas possible ou souhaitée, par exemple, dans un environnement de production où les configurations doivent être appliquées sans délai.  


## Automatisation  
Dans le fichier `ressources/default_values/hosts.json`, les points à tester automatiquement avec le service `--daemon` doivent être présenté sous cette forme:
```
{
  "ip": {
    "device_type": "type",
    "points": [
      "1.2.1(exemple)"
    ]
  }
}
```
Les points de l'appareil à tester automatiquement devront être présents dans le fichier des valeurs par défaut `ressources/default_values/ip.json`.  
exemple:  
```
{
  "1.2.1": {
    "LOCAL_USERNAME": "ME"
  }
}
```
Pour lancer les tâches en arrière plan, utiliser le service daemon de l'appareil.
Exemple:  
`/15 * * * root python3 /chemin du programme/main.py -d -ar`. Ceci lance l'automatisation toutes les 15 minutes

## Mail
### config.ini
Le fichier config.ini stocke les paramètres de configuration de l'email, tels que le serveur SMTP, le port, et l'email du destinataire. Voici un exemple de ce à quoi cela devrait ressembler :  
```
[EMAIL]
smtp_server = adresse du serveur SMTP
smtp_port = port smtp (465 de préférence)
recipient_email = destinataire
subject = 'sujet du mail'
```

### setup keyring
Pour des raisons de sécurité, il est préférable de ne pas stocker les mots de passe directement dans le code ou dans un fichier de configuration en texte clair. Au lieu de cela, nous utilisons keyring, un module Python qui permet de stocker et de récupérer les identifiants de manière sécurisée dans le gestionnaire de mots de passe du système d'exploitation.

1. Activer l'authentification a double facteur dans les mails et générer un mot de passe d'application
Une fois la validation en deux étapes activée, vous ne pourrez plus utiliser votre mot de passe habituel pour accéder à votre compte depuis certaines applications, comme les scripts ou les services tiers. Vous devez donc générer un mot de passe d'application.  
2. Copier ce mot de passe d'application et l'expéditeur du mail (vous) dans le fichier `ressources/setup_keyring.py`:  
```
set_password('email_service', 'email_user', 'VOTRE MAIL')
set_password('email_service', 'email_pass', 'MOT DE PASSE D'APPLICATION GÉNÉRÉ')
```
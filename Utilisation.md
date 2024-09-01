# Setup de CIS conformity Network
## Installation


## ressources: JSON des appareils selon les versions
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
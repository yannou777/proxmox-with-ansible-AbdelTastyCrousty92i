Projet Proxmox - AbdelTastyCrousty92i

## Objectif
Créer et démarrer une VM Lubuntu sur Proxmox avec Ansible (séparation DEV / PRD).

## Structure
- `playbook.yml` : Le script de création.
- `inventories/dev/` : IP et identifiants pour le Développement.
- `inventories/prd/` : IP et identifiants pour la Production.

## ]Instructions 

### Prérequis
- Ansible installé sur un Linux.
- Collection Proxmox (`ansible-galaxy collection install community.proxmox`).
- Dépendances Python (`pip3 install proxmoxer requests`).
- Accès SSH à Proxmox.

### Commandes d'exécution 

**Pour la DEV :**
```bash
ansible-playbook -i inventories/dev/hosts playbook.yml -k
```

**Pour la PRD :**
```bash
ansible-playbook -i inventories/prd/hosts playbook.yml -k
```

(Taper le mot de passe SSH quand on le demande, et prier...)

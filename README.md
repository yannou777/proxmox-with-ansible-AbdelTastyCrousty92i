# [cite_start]Projet Proxmox - AbdelTastyCrousty92i [cite: 86, 102]

## [cite_start]Objectif [cite: 87]
[cite_start]Créer et démarrer une VM Lubuntu sur Proxmox avec Ansible (séparation DEV / PRD)[cite: 75, 117, 118].

## [cite_start]Structure [cite: 88]
- [cite_start]`playbook.yml` : Le script de création[cite: 82].
- [cite_start]`inventories/dev/` : IP et identifiants pour le Développement[cite: 103, 104, 106, 107, 108].
- [cite_start]`inventories/prd/` : IP et identifiants pour la Production[cite: 103, 104, 106, 107, 108].

## [cite_start]Instructions [cite: 89]

### [cite_start]Prérequis [cite: 90]
- [cite_start]Ansible installé sur un Linux[cite: 98, 99].
- [cite_start]Collection Proxmox (`ansible-galaxy collection install community.proxmox`)[cite: 100].
- Dépendances Python (`pip3 install proxmoxer requests`).
- [cite_start]Accès SSH à Proxmox[cite: 90].

### [cite_start]Commandes d'exécution [cite: 91]

**Pour la DEV :**
```bash
ansible-playbook -i inventories/dev/hosts playbook.yml -k
```

**Pour la PRD :**
```bash
ansible-playbook -i inventories/prd/hosts playbook.yml -k
```

(Taper le mot de passe SSH quand on le demande, et prier...)

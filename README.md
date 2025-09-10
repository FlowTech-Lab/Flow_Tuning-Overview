# 🚀 Flow Tuning FPV

Flow Tuning FPV est une plateforme web permettant d'optimiser le tuning des drones FPV sous Betaflight en analysant les fichiers **Blackbox (.bbl)**. L'objectif est d'améliorer les performances de vol en proposant des recommandations adaptées en fonction des données enregistrées lors des vols.

---

## 📊 Fonctionnalités actuelles
- **Upload et parsing des fichiers Blackbox** (modèle, firmware, PID, batterie...)
- **Gestion des drones et de l'historique des Blackbox**
- **Intégration OAuth avec Discord (fonctionnelle)** et Google (en attente)
- **Stockage sécurisé en base PostgreSQL**
- **Interface React moderne avec TailwindCSS**

---

## 🛠️ Technologies utilisées
- **Backend** : Node.js, Express, Passport.js (OAuth)
- **Frontend** : React 19, TailwindCSS 3.3, Axios
- **Base de données** : PostgreSQL (via Docker)
- **Infrastructure** : Docker Compose, Proxmox (VM locale), futur domaine `fpvtuning.flowtech-lab.org`

---

## 🔧 Commandes Docker
```bash
docker compose down -v
docker compose up --build
```

---

## 🔮 Prochaines étapes
- 🌐 **Configurer l'exposition via fpvtuning.flowtech-lab.org**
- 🤖 **Intégrer une IA pour l'optimisation automatique du tuning**
- 📊 **Ajouter un système de comparaison avancée des Blackbox**

---

## 📌 Contact
**FlowTech-Lab** – [GitHub](https://github.com/FlowTech-Lab/Flow_Tuning)

🚀 **Prêt pour la suite !**

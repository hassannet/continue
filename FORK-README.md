# MyContinue - Fork Personnel

## 🎯 Objectif

Version personnalisée de Continue AI Code Assistant avec des modifications spécifiques aux besoins d'Hassan Network.

## 🔄 Fork Information

- **Fork du projet original**: [Continue](https://github.com/continuedev/continue)
- **Branche de développement**: `mycontinue`
- **Version de base**: Continue v1.3.13
- **Version personnalisée**: v1.3.13-hassan.1

## 🚀 Modifications prévues

- [ ] Interface utilisateur personnalisée
- [ ] Intégrations spécifiques
- [ ] Configurations par défaut adaptées
- [ ] Fonctionnalités additionnelles

## 📦 Installation et développement

```bash
# Cloner le fork
git clone https://github.com/hassannet/continue.git
cd continue

# Installer les dépendances
./scripts/install-dependencies.ps1

# Lancer en mode développement
npm run dev  # Interface web sur http://localhost:5173
F5 dans VS Code  # Extension en mode debug
```

## 🔄 Synchronisation avec l'upstream

```bash
# Récupérer les dernières modifications de l'original
git fetch upstream
git checkout main
git merge upstream/main

# Merger dans votre branche de développement
git checkout mycontinue
git merge main
```

## 📋 Journal des modifications

### v1.3.13-hassan.1

- ✅ Configuration initiale du fork
- ✅ Mise en place de la branche de développement
- ✅ Personnalisation des métadonnées du projet

---

**Note**: Ce fork maintient la compatibilité avec le projet original tout en ajoutant des fonctionnalités spécifiques.

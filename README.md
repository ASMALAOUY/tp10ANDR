
# NavigationDrawerDemo 🗂️

Application Android démontrant l'utilisation d'un **Navigation Drawer** avec gestion dynamique de fragments.

---
## demo


https://github.com/user-attachments/assets/cddf126a-0711-41a5-a435-45bdf7a68139


## 📱 Aperçu

| Fragment 1 (Rose) | Fragment 2 (Bleu) | Fragment List |
|:-----------------:|:-----------------:|:-------------:|
| Fond `#F8BBD0` | Fond `#3F51B5` | Liste 10 items |

---

## 🚀 Fonctionnalités

- Menu latéral (Navigation Drawer) avec 3 items
- Navigation entre 3 fragments dynamiques
- `BlankFragment` — fond rose
- `BlankFragment2` — fond bleu
- `FragmentList` — liste scrollable de 10 éléments

---

## 🛠️ Stack technique

| Élément | Valeur |
|---------|--------|
| Langage | Kotlin |
| Min SDK | API 24 (Android 7.0) |
| Template | Navigation UI Activity |
| Composants | Fragment, ListFragment, DrawerLayout, NavigationView |

---

## 📁 Structure du projet

```
app/src/main/
├── java/com/example/navigationdrawerdemo/
│   ├── MainActivity.kt
│   ├── BlankFragment.kt
│   ├── BlankFragment2.kt
│   └── FragmentList.kt
└── res/
    ├── layout/
    │   ├── activity_main.xml
    │   ├── app_bar_main.xml
    │   ├── content_main.xml        ← FrameLayout id="contenu"
    │   ├── nav_header_main.xml
    │   ├── fragment_blank.xml
    │   └── fragment_blank2.xml
    ├── menu/
    │   └── activity_main_drawer.xml
    └── drawable/
        ├── ic_home
        ├── ic_dashboard
        └── ic_list
```

---

## ⚙️ Installation

1. Cloner le projet
```bash
git clone https://github.com/ton-username/NavigationDrawerDemo.git
```
2. Ouvrir dans **Android Studio**
3. Lancer sur un émulateur **API 24+**

---

## 🎓 Objectif pédagogique

> Initiation à la navigation modulaire Android : séparation des écrans, transactions de fragments et personnalisation du menu latéral.

---

## 📄 Licence

MIT

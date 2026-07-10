# 🎂 Happy Birthday App

Une application Android simple développée avec **Kotlin** et **Jetpack Compose** qui affiche une carte d'anniversaire avec une image de fond et un message personnalisé.

---

# 📱 Aperçu

L'application affiche :

- Une image de fond (`androidparty`)
- Un message d'anniversaire centré
- Une signature de l'expéditeur
- Une interface réalisée entièrement avec Jetpack Compose

---

# 📸 Interface

```
+------------------------------------------------+
|                                                |
|             Image de fond                      |
|                                                |
|          Happy Birthday Sam!                   |
|                                                |
|                                  from Emma     |
|                                                |
+------------------------------------------------+
```

---

# 🚀 Fonctionnalités

- Interface réalisée avec Jetpack Compose
- Utilisation de Material 3
- Image de fond transparente
- Message personnalisé
- Signature personnalisée
- Aperçu grâce à @Preview

---

# 🛠 Technologies utilisées

- Kotlin
- Android Studio
- Jetpack Compose
- Material 3
- Android SDK

---

# 📂 Structure du projet

```
app
│
├── java
│   └── com.exemple.happybirthday
│       └── MainActivity.kt
│
├── res
│   ├── drawable
│   │      androidparty.jpg
│   │
│   └── values
│          strings.xml
│
└── AndroidManifest.xml
```

---

# 📖 Description du code

## MainActivity

Point d'entrée de l'application.

Elle :

- active le mode Edge-to-Edge
- applique le thème Material
- affiche la carte d'anniversaire

```kotlin
setContent {
    HappyBirthdayTheme {
        GreetingImage(
            message = "Happy Birthday Sam!",
            from = "from Emma"
        )
    }
}
```

---

## GreetingText()

Cette fonction affiche :

- le message principal
- la signature

Elle utilise un `Column`.

```kotlin
Column {
    Text(...)
    Text(...)
}
```

---

## GreetingImage()

Cette fonction affiche :

- l'image de fond
- le texte au-dessus de l'image

Elle utilise un `Box`.

```kotlin
Box {
    Image(...)
    GreetingText(...)
}
```

---

# 📷 Ressources

L'image utilisée est :

```
res/drawable/androidparty.jpg
```

On la charge avec :

```kotlin
val image = painterResource(R.drawable.androidparty)
```

---

# ▶ Exécution

1. Ouvrir le projet dans Android Studio.
2. Synchroniser Gradle.
3. Vérifier que l'image `androidparty` est présente dans `res/drawable`.
4. Lancer un émulateur ou connecter un téléphone Android.
5. Exécuter l'application.

---

# 📋 Prérequis

- Android Studio Hedgehog ou supérieur
- Kotlin
- Android SDK 24+
- Jetpack Compose

---

# 📦 Dépendances principales

- androidx.activity
- androidx.compose.ui
- androidx.compose.material3
- androidx.compose.foundation

---

# 🎨 Personnalisation

Le message peut être modifié dans :

```kotlin
GreetingImage(
    message = "Happy Birthday Sam!",
    from = "from Emma"
)
```

Exemple :

```kotlin
GreetingImage(
    message = "Joyeux Anniversaire Naomi !",
    from = "De toute l'équipe"
)
```

---

# 📚 Concepts Jetpack Compose utilisés

- @Composable
- @Preview
- Box
- Column
- Image
- Text
- Modifier
- Alignment
- Padding
- MaterialTheme
- Surface
- ContentScale

---

# 👨‍💻 Auteur

Projet réalisé dans le cadre de l'apprentissage de **Jetpack Compose**.

Développé en **Kotlin** avec **Android Studio**.

---

# 📄 Licence

Projet éducatif.
Libre d'être utilisé à des fins d'apprentissage.

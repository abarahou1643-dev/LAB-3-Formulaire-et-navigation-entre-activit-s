

#  FORMULAIRE APP - Application Android

## Démonstration


https://github.com/user-attachments/assets/fe0211a0-264d-4110-9a60-2a515d54d236




https://github.com/user-attachments/assets/e08fa657-a030-4e86-a782-23c13fca6912




##  Téléchargement
<!-- 
 LIEN_DRIVE_PROJET 
-->

**[ https://drive.google.com/file/d/12iFSp1krHgDD9KfRylX5WBjrinZ1anoS/view?usp=sharing]

##  Description
Application Android de formulaire permettant de saisir des informations personnelles et d'afficher un récapitulatif. Développée dans le cadre d'un TP Android.

##  Objectifs du TP
- Maîtriser la création d'interfaces Android avec XML
- Implémenter la navigation entre activités
- Gérer le passage de données via Intent
- Valider les saisies utilisateur
- Afficher dynamiquement des données

##  Technologies Utilisées
- **Langage** : Java
- **SDK Minimum** : API 24 (Android 7.0)
- **Architecture** : Activities + Intent
- **Layout** : XML avec LinearLayout et ScrollView

##  Fonctionnalités

###  Écran Principal (MainActivity)
- Saisie des informations personnelles
- Validation des champs obligatoires
- Vérification du format email
- Navigation vers l'écran récapitulatif

###  Écran Récapitulatif (Screen2Activity)
- Affichage formaté des données saisies
- Gestion des valeurs nulles ou vides
- Bouton de retour à l'écran principal

##  Structure du Projet

```
form/
├── app/src/main/
│   ├── java/com/example/form/
│   │   ├── MainActivity.java
│   │   └── Screen2Activity.java
│   ├── res/layout/
│   │   ├── activity_main.xml
│   │   └── activity_screen2.xml
│   ├── res/values/
│   │   ├── strings.xml
│   │   ├── colors.xml
│   │   └── themes.xml
│   └── AndroidManifest.xml
```

##  Fichiers Principaux

###  `MainActivity.java`
Gère l'écran de formulaire avec validation et navigation.

###  `Screen2Activity.java`
Affiche le récapitulatif des informations saisies.

###  `activity_main.xml`
Interface utilisateur du formulaire avec ScrollView.

###  `activity_screen2.xml`
Interface de l'écran récapitulatif.

##  Installation et Exécution

### Prérequis
- Android Studio (version récente)
- SDK Android API 24+
- Émulateur ou appareil Android

### Étapes
1. **Ouvrir le projet** dans Android Studio
2. **Synchroniser** les dépendances Gradle
3. **Choisir** un émulateur ou appareil
4. **Cliquer sur Run ()**



##  Code Principal

### Navigation entre écrans
```java
Intent intent = new Intent(MainActivity.this, Screen2Activity.class);
intent.putExtra("nom", nom);
intent.putExtra("email", email);
startActivity(intent);
```

### Validation des données
```java
if (sNom.isEmpty() || sEmail.isEmpty()) {
    Toast.makeText(this, "Nom et Email obligatoires", Toast.LENGTH_SHORT).show();
    return;
}
```

## Interface Utilisateur

### Design
- Interface claire et intuitive
- Titre attractif avec icône
- Champs de saisie bien espacés
- Boutons d'action visibles

### Expérience Utilisateur
- Validation en temps réel
- Messages d'erreur explicites
- Navigation fluide
- Affichage responsive

##  Dépendances

### `build.gradle.kts`
```kotlin
dependencies {
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.10.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
}
```


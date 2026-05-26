LAB 18 – VIEWMODEL ET LIVEDATA EN ANDROID

Cours : Programmation Mobile – Android avec Java


OBJECTIFS

- Comprendre pourquoi une variable classique est perdue lors d’une rotation d’écran.
- Voir la limite de onSaveInstanceState() (ancienne méthode).
- Maîtriser ViewModel (survit automatiquement à la destruction/re-création de l’Activity).
- Maîtriser LiveData (observable lifecycle-aware : met à jour l’UI uniquement quand l’Activity est active).
- Découvrir les concepts : LifecycleOwner, Observer, ViewModelStore, MutableLiveData vs LiveData, setValue vs postValue.
- Tester des scénarios réels : rotation, changement de thème, kill processus, thread background.


THÉORIE RAPIDE (à lire avant de coder)

Quand l’écran tourne, Android détruit l’Activity (onDestroy) et en recrée une nouvelle (onCreate). Les variables d’instance sont perdues (sauf sauvegarde manuelle). onSaveInstanceState() est limité : ne gère que les types primitifs, pas les objets complexes ni les threads.

ViewModel : Android le conserve dans un ViewModelStore lié au cycle de vie. Il survit à la rotation et même à une destruction temporaire.

LiveData : observable qui respecte le cycle de vie. Il met à jour l’UI uniquement si l’Activity est STARTED ou RESUMED → pas de crash, pas de fuite mémoire.

Ceci est la base de l’architecture MVVM recommandée par Google.


CRÉER LE PROJET + AJOUTER LES DÉPENDANCES (5 minutes – OBLIGATOIRE)

1. Android Studio → New Project → Empty Activity.
   Nom : ViewModelLiveDataDemoEnrichi
   Langage : Java
   Minimum SDK : API 24
   Finish.

2. Ouvrir build.gradle (Module : app). Ajouter dans dependencies :

   def lifecycle_version = "2.10.0"
   implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
   implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"

3. Synchroniser le projet (Sync Now).


PARTIE 1 – VERSION SANS VIEWMODEL/LIVEDATA (12 minutes)
(Le problème classique)

Layout activity_main.xml :

- TextView (tvCount) affichant le compteur (texte "0" au centre, taille 80sp)
- Bouton INCRÉMENTER (btnIncrement)
- Bouton DÉCRÉMENTER (btnDecrement)
- Bouton RÉINITIALISER (btnReset)
Disposition verticale centrée.

MainActivity.java (sans ViewModel) :

- Déclarer une variable d’instance int count = 0.
- Dans onCreate, restaurer count via savedInstanceState si non nul.
- updateUI() met à jour le TextView.
- Les clics modifient count et appellent updateUI().
- Surcharger onSaveInstanceState(Bundle outState) pour sauvegarder count (avec putInt).

Démonstration : Lancer l’app, incrémenter plusieurs fois, tourner l’écran (Ctrl+F11). Le compteur revient à 0. Problème : la variable est perdue et onSaveInstanceState ne suffit pas pour des données complexes.


PARTIE 2 – VERSION AVEC VIEWMODEL + LIVEDATA (20 minutes)

Créer une classe CountViewModel (package viewmodel ou dans le même package).

Code CountViewModel.java :

public class CountViewModel extends ViewModel {
    private final MutableLiveData<Integer> count = new MutableLiveData<>(0);

    public LiveData<Integer> getCount() {
        return count;  // exposé en LiveData (immutable côté UI)
    }

    public void increment() {
        int current = count.getValue() != null ? count.getValue() : 0;
        count.setValue(current + 1);
    }

    public void decrement() {
        int current = count.getValue() != null ? count.getValue() : 0;
        count.setValue(current - 1);
    }

    public void reset() {
        count.setValue(0);
    }
}

Modifier MainActivity (version ViewModel) :

- Supprimer la variable count et updateUI().
- Déclarer private CountViewModel viewModel.
- Dans onCreate, obtenir le ViewModel via new ViewModelProvider(this).get(CountViewModel.class).
- Observer le LiveData avec viewModel.getCount().observe(this, count -> tvCount.setText(String.valueOf(count))).
- Les clics appellent viewModel.increment(), viewModel.decrement(), viewModel.reset().
- Supprimer onSaveInstanceState().

Démonstration : Incrémenter plusieurs fois, tourner l’écran. Le compteur est conservé. ViewModel survit à la rotation.


TESTS APPROFONDIS (10 minutes – à faire absolument)

- Rotation multiple : tourner l’écran 5 fois rapidement → le compteur reste correct.
- Changer le thème système (mode sombre) → l’Activity est recréée → le compteur reste.
- Mettre l’app en arrière-plan puis la tuer via les paramètres (Forcer l’arrêt) → rouvrir l’app → le compteur recommence à 0 (car ViewModel lié à l’Activity, détruit avec le processus). C’est normal.
- Simuler un processus tué : Android Studio → "Terminate process" ou utiliser "Don’t keep activities" dans les options développeur → vérifier que l’observateur se réabonne correctement.
- Ajouter un thread background (ex: postValue avec délai) : LiveData accepte setValue (thread principal) et postValue (thread secondaire).


TABLEAU COMPARATIF (à retenir)

Sans ViewModel/LiveData :
- Survie à la rotation : Non (perte de données)
- Sur vie au kill processus : Non (perte totale)
- Gestion des threads background : Complexe (risque de crash)
- Observateur lifecycle-aware : Non (il faut gérer manuellement)
- Complexité du code : Faible au départ, mais devient vite ingérable

Avec ViewModel + LiveData :
- Survie à la rotation : Oui
- Sur vie au kill processus : Non (par conception, le ViewModel est lié à l’Activity)
- Gestion des threads background : Simple (postValue)
- Observateur lifecycle-aware : Oui (pas de fuite mémoire)
- Complexité du code : Structure claire (MVVM)


BONUS AVANCÉS (à tester maintenant)

- Partager un ViewModel entre plusieurs fragments (activity-scoped).
- Utiliser Transformations.map ou Transformations.switchMap sur LiveData.
- Transmettre un ViewModel via ViewModelProvider(requireActivity()) dans un Fragment.
- Ajouter SavedStateHandle pour survivre au kill processus (extend ViewModel avec constructor(SavedStateHandle handle)).
- Tester avec un timer (CountDownTimer) qui met à jour le LiveData avec postValue().


CONCLUSION

Ce laboratoire démontre pourquoi ViewModel et LiveData sont indispensables pour gérer l’UI en respectant le cycle de vie Android. ViewModel conserve les données lors des changements de configuration, et LiveData met à jour l’UI de manière sûre (seulement quand l’Activity est active). Ces concepts forment la base de l’architecture Jetpack MVVM, utilisée dans la majorité des applications Android modernes.

Pour aller plus loin : ajouter un repository, Room, et un thread asynchrone (Coroutines ou RxJava).

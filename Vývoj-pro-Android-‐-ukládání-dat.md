
# Vývoj pro Android - ukládání dat

## Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Níže jsou uvedeny nejběžnější způsoby ukládání dat:

## 1. SharedPreferences
Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference. Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace.

### Ukázka kódu:
```kotlin
// Uložení hodnoty do SharedPreferences
val sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE)
with (sharedPreferences.edit()) {
    putString("username", "JohnDoe")
    apply()
}

// Získání hodnoty ze SharedPreferences
val sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE)
val username = sharedPreferences.getString("username", "DefaultUser")
```

## 2. Internal Storage
Ukládání dat v rámci soukromého úložiště aplikace na zařízení uživatele. Data jsou přístupná pouze z aplikace, která je vytvořila.

### Ukázka kódu:
```kotlin
// Uložení dat do interního úložiště
val filename = "myfile"
val fileContents = "Hello World!"
openFileOutput(filename, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}

// Načtení dat z interního úložiště
openFileInput(filename).bufferedReader().useLines { lines ->
    val content = lines.fold("") { some, text ->
        "$some
$text"
    }
}
```

## 3. External Storage
Ukládání dat na externí úložiště, jako je SD karta nebo vestavěné externí úložiště zařízení.

### Ukázka kódu:
```kotlin
// Kontrola, zda je externí úložiště dostupné
val isExternalStorageWritable = Environment.getExternalStorageState() == Environment.MEDIA_MOUNTED

// Uložení dat na externí úložiště
val file = File(getExternalFilesDir(null), "myfile.txt")
file.writeText("Hello External Storage!")
```

## 4. SQLite
SQL databáze, která je vestavěná přímo v Androidu.

### Ukázka kódu:
```kotlin
// Vytvoření nebo otevření SQLite databáze
val db = openOrCreateDatabase("MyDatabase", MODE_PRIVATE, null)
db.execSQL("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT)")

// Vložení dat do tabulky
db.execSQL("INSERT INTO users (name) VALUES ('John Doe')")

// Načtení dat z tabulky
val cursor = db.rawQuery("SELECT * FROM users", null)
cursor.use {
    if (it.moveToFirst()) {
        do {
            val name = it.getString(it.getColumnIndexOrThrow("name"))
        } while (it.moveToNext())
    }
}
```

## 5. Room Database
Abstrakční vrstva nad SQLite, která zjednodušuje práci s databází pomocí anotací.

### Ukázka kódu:
```kotlin
// Entity (tabulka)
@Entity
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int,
    val name: String
)

// DAO (Data Access Object)
@Dao
interface UserDao {
    @Insert
    suspend fun insert(user: User)

    @Query("SELECT * FROM User")
    suspend fun getAllUsers(): List<User>
}

// RoomDatabase
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}

// Použití Room
val db = Room.databaseBuilder(applicationContext, AppDatabase::class.java, "MyDatabase").build()
val user = User(0, "John Doe")
db.userDao().insert(user)
```

## 6. Content Providers
Poskytovatelé obsahu umožňují aplikacím sdílet data mezi sebou.

### Ukázka kódu:
```kotlin
// Přístup k datům kontaktů pomocí Content Provideru
val cursor = contentResolver.query(ContactsContract.Contacts.CONTENT_URI, null, null, null, null)
cursor?.use {
    if (it.moveToFirst()) {
        do {
            val contactName = it.getString(it.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME))
        } while (it.moveToNext())
    }
}
```

## 7. DataStore
Moderní alternativa k SharedPreferences, která je efektivnější a podporuje asynchronní operace.

### Ukázka kódu:
```kotlin
// Uložení hodnoty do DataStore
val dataStore: DataStore<Preferences> = createDataStore(name = "settings")
val USERNAME_KEY = preferencesKey<String>("username")

runBlocking {
    dataStore.edit { settings ->
        settings[USERNAME_KEY] = "JohnDoe"
    }
}

// Načtení hodnoty z DataStore
val usernameFlow: Flow<String> = dataStore.data.map { preferences ->
    preferences[USERNAME_KEY] ?: "DefaultUser"
}
```

## 8. Cloud-based Storage
Ukládání dat na vzdáleném serveru, například v rámci služby Firebase.

### Ukázka kódu (Firebase Firestore):
```kotlin
// Inicializace Firebase Firestore
val db = FirebaseFirestore.getInstance()

// Vložení dat do Firestore
val user = hashMapOf(
    "first" to "John",
    "last" to "Doe"
)
db.collection("users").add(user)

// Načtení dat z Firestore
db.collection("users").get().addOnCompleteListener { task ->
    if (task.isSuccessful) {
        for (document in task.result) {
            Log.d("Firestore", "${document.id} => ${document.data}")
        }
    }
}
```

# Další možnosti ukládání dat v Androidu

## 9. Encrypted SharedPreferences

Tato metoda je podobná klasickým `SharedPreferences`, ale přidává šifrování pro lepší ochranu citlivých dat, jako jsou přihlašovací údaje nebo tokeny. Je ideální pro aplikace, které pracují s citlivými údaji.

```java
MasterKey masterKey = new MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build();

SharedPreferences sharedPreferences = EncryptedSharedPreferences.create(
    context,
    "secret_shared_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
);

// Použijte SharedPreferences a editor jako obvykle
SharedPreferences.Editor editor = sharedPreferences.edit();
```

Zdroj: [Android Developers - EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences)

## 10. Cache Storage (Cache Directory)

Cache slouží jako dočasné úložiště, kde můžete ukládat data, která mohou být rychle obnovena, například obrázky nebo JSON soubory. Cache data mohou být odstraněna systémem při nedostatku paměti.

```kotlin
object FileUtil {

    fun createAndWriteToCache(context: Context, fileName: String, data: String, isSuccess: (Boolean) -> (Unit)) {
        val cacheDir: File = context.cacheDir
        val myFile = File(cacheDir, fileName)

        try {
            BufferedOutputStream(FileOutputStream(myFile)).use { bos ->
                bos.write(data.toByteArray())
                isSuccess(true)
            }
        } catch (e: IOException) {
            e.printStackTrace()
            isSuccess(false)
        }
    }
}
```

Zdroj: [Medium - Store Data in Cache directory](https://medium.com/@androiddevelopers/storing-data-in-cache-directory)

## 11. Proto DataStore

`Proto DataStore` je alternativní způsob ukládání strukturovaných dat pomocí protokolů (Protocol Buffers). Tato metoda je efektivnější pro serializaci složitějších datových struktur.

```kotlin
val dataStore = context.createDataStore(
    fileName = "user_prefs.pb",
    serializer = UserPreferencesSerializer
)

val userPreferences = dataStore.data.first()
```

Zdroj: [Android Developers - Proto DataStore](https://developer.android.com/topic/libraries/architecture/datastore)

## Přehled možností ukládání dat

Správný výběr úložiště závisí na specifických potřebách aplikace. Níže je přehled faktorů, které mohou ovlivnit rozhodnutí vývojářů:

- **Bezpečnost:** Pokud aplikace pracuje s citlivými údaji, jako jsou přihlašovací údaje, zvažte použití `Encrypted SharedPreferences` nebo šifrované databáze `Room`.
- **Výkon:** Pro rychlý přístup k malým a méně složitým datům je ideální `SharedPreferences` nebo `DataStore`.
- **Synchronizace dat:** Pokud potřebujete synchronizaci mezi zařízeními, použijte cloudové služby, například Firebase nebo Google Cloud.
- **Kapacita dat:** Pro ukládání velkých dat, například obrázků nebo videí, použijte externí úložiště (External Storage).

## Tabulka srovnání metod

| Metoda                     | Rychlost  | Velikost dat      | Zabezpečení                | Snadnost implementace |
|-----------------------------|-----------|-------------------|----------------------------|-----------------------|
| SharedPreferences            | Vysoká    | Malá              | Nízká                      | Jednoduchá            |
| Encrypted SharedPreferences   | Střední   | Malá              | Vysoká                     | Střední               |
| Internal Storage             | Vysoká    | Střední           | Vysoká                     | Jednoduchá            |
| External Storage             | Střední   | Velká             | Nízká (pokud není šifrováno)| Střední               |
| SQLite                       | Střední   | Střední až velká  | Vysoká (s šifrováním)       | Složitější            |
| Room Database                | Střední   | Střední až velká  | Vysoká (s šifrováním)       | Střední               |
| DataStore                    | Vysoká    | Malá              | Střední                    | Střední               |
| Cloud-based storage          | Závisí na síti | Velká        | Závisí na implementaci      | Střední               |

## Osvědčené postupy

Při práci s ukládáním dat v aplikacích dodržujte následující principy:

1. **Správa oprávnění:** Pokud aplikace používá externí úložiště nebo přistupuje k citlivým datům, správně spravujte oprávnění.
2. **Optimalizace výkonu:** Ukládejte pouze nezbytná data a pro méně důležitá data používejte cache.
3. **Bezpečnost:** Při práci s citlivými daty používejte šifrování, například `Encrypted SharedPreferences` nebo šifrovanou databázi `Room`.
4. **Zálohování a obnova dat:** Implementujte možnost zálohování dat v případě, že aplikace může přijít o důležitá data.
5. **Práce s velkými datovými sadami:** Pokud pracujete s velkými datovými objemy, použijte `SQLite` nebo `Room` pro efektivní správu dat.

Všechny výše uvedené poznatky jsou založeny na zkušenostech autora, a tak se mohou lišit dle individuálních potřeb vývojářů.


# Vánoční aplikace – Adventní kalendář: Krok za krokem

Tato wiki stránka popisuje vývoj aplikace Adventní kalendář pro Android. Aplikace slouží k odemykání obsahu (vánoční tipy, recepty, krátká videa) pro jednotlivé dny od 1. do 24. prosince. Obsah pro dny 1 až 23 je náhodně vybírán z předem definovaného pole, zatímco den 24 zobrazuje speciální obsah s textem „VELESELÉ VÁNOVE“ a obrázkem dárku.

## Obsah

- [Úvod](#úvod)
- [Použité technologie](#použité-technologie)
- [Struktura projektu](#struktura-projektu)
- [Implementace layoutů](#implementace-layoutů)
- [Datová třída a obsah](#datová-třída-a-obsah)
- [Logika odemykání políček](#logika-odemykání-políček)
- [Reset tlačítko](#reset-tlačítko)
- [Implementace detailu dne](#implementace-detailu-dne)
- [Testování a další kroky](#testování-a-další-kroky)
- [Jak vložit Wiki na GitHub](#jak-vložit-wiki-na-github)

---

## Úvod

Cílem této aplikace je simulovat adventní kalendář, ve kterém uživatel každý den odemyká nové okénko. Každé okénko obsahuje text, obrázek a (v případě testovací verze) náhodně vybraný obsah z předem definovaného seznamu. Pro den 24 je obsah pevně definován jako speciální zpráva „VELESELÉ VÁNOVE“ s obrázkem dárku.

## Použité technologie

- **Android SDK** (Kotlin)
- **SharedPreferences** – pro uložení stavu odemčených dnů
- **GridView** – pro zobrazení kalendáře
- **Fragmenty** – pro oddělení UI částí (kalendář, detail dne)
- **XML layouty** – pro definici uživatelského rozhraní

## Struktura projektu

Projekt je rozdělen do následujících částí:

- **MainActivity.kt** – hlavní aktivita, která hostí fragmenty.
- **CalendarFragment.kt** – fragment zobrazující mřížku s dny (1–24).
- **DayDetailFragment.kt** – fragment pro zobrazení detailního obsahu vybraného dne.
- **CalendarAdapter.kt** – adapter pro GridView, který vykresluje jednotlivé dny a určuje, zda jsou odemčeny či zamčené.
- **AdventItem.kt** – datová třída definující obsah okénka a seznam sampleItems s příklady obsahu.

## Implementace layoutů

### 1. Layout hlavní aktivity (activity_main.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

### 2. Layout kalendáře (fragment_calendar.xml)

Kalendář je definován jako vertikální LinearLayout obsahující tlačítko pro reset a GridView pro zobrazení dnů:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/calendarContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <Button
        android:id="@+id/btnReset"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Reset" />

    <GridView
        android:id="@+id/gridCalendar"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:numColumns="4"
        android:verticalSpacing="8dp"
        android:horizontalSpacing="8dp"
        android:paddingTop="16dp" />

</LinearLayout>
```

### 3. Layout položky kalendáře (item_day.xml)

Každá položka kalendáře zobrazuje číslo dne a vizuálně rozlišuje odemčené a zamčené dny:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/tvDay"
    android:layout_width="80dp"
    android:layout_height="80dp"
    android:gravity="center"
    android:textSize="24sp"
    android:textColor="@android:color/white"
    android:background="@drawable/bg_day_locked" />
```

### 4. Layout detailu dne (fragment_day_detail.xml)

Detail dne obsahuje ImageView pro obrázek a TextView pro textový obsah:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <ImageView
            android:id="@+id/ivContent"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:scaleType="centerCrop"
            android:src="@drawable/placeholder" />

        <TextView
            android:id="@+id/tvContent"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:paddingTop="16dp"
            android:textSize="18sp" />

    </LinearLayout>
</ScrollView>
```

## Datová třída a obsah

Vytvořte soubor `AdventItem.kt` v balíčku projektu:

```kotlin
package com.example.myapp015avanocniappka

data class AdventItem(
    val title: String,
    val text: String,
    val imageName: String
)

val sampleItems = listOf(
    AdventItem(
        title = "Sváteční ranní procházka",
        text = "Začněte den krátkou procházkou v zasněžené krajině. Vychutnejte si klid a čerstvý vzduch, načerpejte inspiraci pro sváteční náladu a nezapomeňte si vzít s sebou šálek horké kávy nebo čaje.",
        imageName = "prochazka.jpg"
    ),
    AdventItem(
        title = "Zázvorové cukroví",
        text = "Ingredience:\n• 200 g hladké mouky\n• 100 g medu\n• 50 g mletého zázvoru\n• 1 vejce\n• 1 lžička prášku do pečiva\n\nPostup:\n1. Smíchejte suché ingredience.\n2. Přidejte med a vejce a vypracujte těsto.\n3. Vyválejte těsto na cca 5 mm a vykrajujte tvary.\n4. Pečte při 180 °C 10–12 minut.\n5. Nechte vychladnout a posypte moučkovým cukrem.",
        imageName = "zazvorove_cukrovi.jpg"
    ),
    AdventItem(
        title = "Domácí svařené víno",
        text = "Nalijte 750 ml červeného vína do hrnce. Přidejte plátky pomeranče, 2–3 tyčinky skořice a 3–4 hřebíčky. Zahřívejte na mírném ohni, aby se nápoj jen jemně provařil, a podávejte v horkých hrncích.",
        imageName = "svarene_vino.jpg"
    )
)
```

## Logika odemykání políček

### Ukládání stavu

Stav odemčených dnů je ukládán do **SharedPreferences** pod klíčem `unlockedDays`. Při spuštění aplikace se načte kolekce odemčených dnů, která se následně využívá při vykreslování položek v GridView.

### Kontrola dostupnosti dne

Pro testovací účely se okénko odemyká, pokud je aktuální den (získaný pomocí `Calendar.getInstance()`) větší nebo roven číslu políčka:

```kotlin
private fun isDayAvailable(day: Int): Boolean {
    val currentDay = java.util.Calendar.getInstance().get(java.util.Calendar.DAY_OF_MONTH)
    return currentDay >= day
}
```

Tato funkce zajistí, že pokud je například dnes 15., budou dostupná okénka pro dny 1 až 15.

## Reset tlačítko

Reset tlačítko, definované v layoutu kalendáře, vymaže uložené odemčené dny ze SharedPreferences a obnoví zobrazení kalendáře. Obsluha tlačítka je implementována v **CalendarFragment.kt**:

```kotlin
resetButton.setOnClickListener {
    // Vymazání uložených odemčených dnů
    unlockedDays.clear()
    prefs.edit().remove("unlockedDays").apply()
    adapter.notifyDataSetChanged()
}
```

## Implementace detailu dne

Fragment **DayDetailFragment.kt** načítá detailní obsah pro vybraný den. Pokud se jedná o den 24, zobrazí se speciální obsah s titulkem „VELESELÉ VÁNOVE“ a obrázkem dárku. U ostatních dnů se náhodně vybírá obsah z pole `sampleItems`:

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    val tvContent = view.findViewById<TextView>(R.id.tvContent)
    val ivContent = view.findViewById<ImageView>(R.id.ivContent)

    // Výběr obsahu na základě dne
    val contentItem: AdventItem = if (day == 24) {
        AdventItem(
            title = "VELESELÉ VÁNOVE",
            text = "Dnes máte speciální dárek! Užijte si svátky s radostí a štěstím.",
            imageName = "darek.jpg"
        )
    } else {
        sampleItems.random()  // Náhodně vybraný obsah
    }

    // Nastavení textu a obrázku
    tvContent.text = "${contentItem.title}\n\n${contentItem.text}"
    val resourceId = resources.getIdentifier(
        contentItem.imageName.substringBeforeLast('.'),
        "drawable",
        requireActivity().packageName
    )
    if (resourceId != 0) {
        ivContent.setImageResource(resourceId)
    } else {
        ivContent.setImageResource(R.drawable.placeholder)
    }
}
```

## Testování a další kroky

1. **Testování:**  
   - Spusťte aplikaci a ověřte, že v kalendáři jsou správně zobrazeny dny a vizuální indikace odemčených políček.
   - Kliknutím na den se otevře detail, kde se zobrazí náhodně vybraný obsah nebo speciální obsah pro den 24.
   - Reset tlačítko vymaže stav odemčených dnů a obnoví kalendář.

2. **Další kroky:**  
   - Integrace dynamického obsahu (např. z Firebase/Firestore) pro snadnou aktualizaci textů a obrázků.
   - Vylepšení UI/UX – přidání animací, efektů a lepšího designu.
   - Rozšíření logiky odemykání – například integrace s aktuálním datem v kontextu celého roku.
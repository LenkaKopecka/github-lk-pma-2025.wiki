Vítejte na wiki stránce projektu MyAppBudget. Tento dokument slouží jako průvodce pro pochopení a vývoj této jednoduché aplikace pro správu osobních financí v Android Studio.

# Co aplikace dělá?
**MyAppBudget** je aplikace pro Android, která uživatelům umožňuje sledovat jejich příjmy a výdaje. Uživatelé mohou:
* Zaznamenávat nové transakce (příjmy i výdaje).
* Přiřazovat transakce ke kategoriím.
* Prohlížet si historii svých transakcí.
* Nastavit si měsíční rozpočtový limit.Aplikace je postavena na moderních Android technologiích, jako jsou Kotlin, MVVM architektura, Coroutines, Flow, Room pro databázi a Jetpack DataStore pro uživatelská nastavení.

# Jak si aplikaci naprogramovat
Následující kroky vás provedou tvorbou aplikace od začátku.

## 1) Nastavení projektu a závislostí
Nejprve je potřeba nastavit build.gradle.kts soubor v modulu app. Ujistěte se, že máte povolený viewBinding a přidejte potřebné závislosti.

``` // Váš app/build.gradle.kts

plugins {id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("androidx.navigation.safeargs.kotlin")
    id("kotlin-kapt")
}

android {
    // ...
    buildFeatures {
        viewBinding = true
    }
}

dependencies {
    // Základní UI komponenty
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")

    // Navigation Component pro navigaci mezi fragmenty
    implementation("androidx.navigation:navigation-fragment-ktx:2.7.6")
    implementation("androidx.navigation:navigation-ui-ktx:2.7.6")

    // ViewModel a LiveData pro MVVM architekturu
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.7.0")

    // Room pro lokální databázi
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")

    // DataStore pro uživatelská nastavení
    implementation("androidx.datastore:datastore-preferences:1.0.0")

    // Knihovna pro grafy
    implementation("com.github.PhilJay:MPAndroidChart:v3.1.0")
} 
```

Po úpravě souboru klikněte na Sync Now.

## 2) Vytvoření databáze (Room)
Vytvoříme si kompletní architekturu pro práci s daty.

a) Entita Transaction.kt

Tato datová třída reprezentuje jednu transakci v databázi.

``` import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "transactions")
data class Transaction(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val title: String,
    val amount: Double,
    val category: String,
    val date: Long,
    val type: String // "income" nebo "expense"
) 
```

b) BudgetDao.kt (Data Access Object)

Toto rozhraní definuje, jaké operace můžeme s databází provádět (vkládání, mazání, výběr dat).

``` import androidx.room.*
import kotlinx.coroutines.flow.Flow

@Dao
interface BudgetDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertTransaction(transaction: Transaction)

    @Delete
    suspend fun deleteTransaction(transaction: Transaction)

    @Query("SELECT * FROM transactions ORDER BY date DESC")
    fun getAllTransactions(): Flow<List<Transaction>>
} 
```

c) AppDatabase.kt

Tato třída inicializuje a vytváří samotnou databázi.

``` import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(entities = [Transaction::class], version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {

    abstract fun budgetDao(): BudgetDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "budget_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
} 
```

## 3) Nastavení uživatelských preferencí (DataStore)

Pro ukládání jednoduchých nastavení, jako je symbol měny nebo měsíční limit, použijeme DataStore.

a) UserPreferencesKeys.kt

Definuje klíče pro hodnoty, které chceme ukládat.

``` import androidx.datastore.preferences.core.intPreferencesKey
import androidx.datastore.preferences.core.stringPreferencesKey

object UserPreferencesKeys {
    val CURRENCY_SYMBOL = stringPreferencesKey("currency_symbol")
    val MONTHLY_LIMIT = intPreferencesKey("monthly_limit")
} 
```

b) DataStoreModule.kt

Vytvoří globálně dostupnou instanci DataStore.

``` import android.content.Context
import androidx.datastore.preferences.preferencesDataStore

val Context.settingsDataStore by preferencesDataStore("settings")```

c) UserPreferencesRepository.kt

Třída pro bezpečnou a čistou práci s DataStore.

``` import android.content.Context
import androidx.datastore.preferences.core.edit
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

class UserPreferencesRepository(private val context: Context) {
    private val dataStore = context.settingsDataStore

    suspend fun setCurrencySymbol(symbol: String) {
        dataStore.edit { prefs ->
            prefs[UserPreferencesKeys.CURRENCY_SYMBOL] = symbol
        }
    }

    val currencySymbolFlow: Flow<String> = dataStore.data.map { prefs ->
        prefs[UserPreferencesKeys.CURRENCY_SYMBOL] ?: "Kč" // Výchozí hodnota
    }

    suspend fun setMonthlyLimit(limit: Int) {
        dataStore.edit { prefs ->
            prefs[UserPreferencesKeys.MONTHLY_LIMIT] = limit
        }
    }

    val monthlyLimitFlow: Flow<Int> = dataStore.data.map { prefs ->
        prefs[UserPreferencesKeys.MONTHLY_LIMIT] ?: 20000 // Výchozí hodnota
    }
}
```

## 4) Vytvoření ViewModel a Repository

Propojíme data s uživatelským rozhraním pomocí MVVM architektury.

a) TransactionRepository.kt

Zprostředkovává komunikaci mezi ViewModel a zdroji dat (Room databáze).

``` import kotlinx.coroutines.flow.Flow

class TransactionRepository(private val budgetDao: BudgetDao) {

    val allTransactions: Flow<List<Transaction>> = budgetDao.getAllTransactions()

    suspend fun insert(transaction: Transaction) {
        budgetDao.insertTransaction(transaction)
    }

    suspend fun delete(transaction: Transaction) {
        budgetDao.deleteTransaction(transaction)
    }
} 
```

b) TransactionViewModel.kt

Obsahuje business logiku a data pro UI. Přežívá změny konfigurace (např. otočení obrazovky).

``` import android.app.Application
import androidx.lifecycle.*
import kotlinx.coroutines.launch

class TransactionViewModel(application: Application) : AndroidViewModel(application) {

    private val repository: TransactionRepository
    val allTransactions: LiveData<List<Transaction>>

    init {
        val budgetDao = AppDatabase.getDatabase(application).budgetDao()
        repository = TransactionRepository(budgetDao)
        allTransactions = repository.allTransactions.asLiveData()
    }

    fun insert(transaction: Transaction) = viewModelScope.launch {
        repository.insert(transaction)
    }

    fun delete(transaction: Transaction) = viewModelScope.launch {
        repository.delete(transaction)
    }
} 
```

## 5) Tvorba uživatelského rozhraní (Layout XML a Fragmenty)

Nyní se zaměříme na to, co uživatel uvidí.

a) fragment_add_edit_transaction.xml

``` <?xml version="1.0" encoding="utf-8"?>
<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F8F9FA"
    android:fillViewport="true">

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="24dp">

        <TextView
            android:id="@+id/tvHeader"
            android:text="Nová transakce"
            android:textSize="28sp"
            android:textStyle="bold"
            android:textColor="#333333"
            android:layout_marginBottom="24dp"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintTop_toTopOf="parent"/>

        <com.google.android.material.card.MaterialCardView
            android:id="@+id/cardForm"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            app:cardCornerRadius="16dp"
            app:cardElevation="4dp"
            app:cardBackgroundColor="#FFFFFF"
            app:strokeWidth="0dp"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintTop_toBottomOf="@id/tvHeader">

            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="24dp">

                <TextView
                    android:text="Typ transakce"
                    android:textSize="14sp"
                    android:textColor="#757575"
                    android:layout_marginBottom="8dp"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>

                <RadioGroup
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="horizontal"
                    android:layout_marginBottom="24dp">

                    <RadioButton
                        android:id="@+id/rbExpense"
                        android:text="Výdaj"
                        android:checked="true"
                        android:buttonTint="#F44336"
                        android:layout_width="0dp"
                        android:layout_weight="1"
                        android:layout_height="wrap_content"/>

                    <RadioButton
                        android:id="@+id/rbIncome"
                        android:text="Příjem"
                        android:buttonTint="#4CAF50"
                        android:layout_width="0dp"
                        android:layout_weight="1"
                        android:layout_height="wrap_content"/>
                </RadioGroup>

                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="Název"
                    app:startIconDrawable="@drawable/ic_other"
                    app:startIconTint="#4A148C"
                    app:boxStrokeColor="#4A148C"
                    app:hintTextColor="#4A148C">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/etTitle"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"/>
                </com.google.android.material.textfield.TextInputLayout>

                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="16dp"
                    android:hint="Částka"
                    app:startIconDrawable="@drawable/ic_salary"
                    app:startIconTint="#4A148C"
                    app:boxStrokeColor="#4A148C"
                    app:hintTextColor="#4A148C">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/etAmount"
                        android:inputType="numberDecimal"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"/>
                </com.google.android.material.textfield.TextInputLayout>

                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox.ExposedDropdownMenu"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="16dp"
                    android:hint="Kategorie"
                    app:startIconDrawable="@drawable/ic_shopping"
                    app:startIconTint="#4A148C"
                    app:boxStrokeColor="#4A148C"
                    app:hintTextColor="#4A148C">

                    <AutoCompleteTextView
                        android:id="@+id/etCategory"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:inputType="textCapSentences"
                        android:text="Ostatní"/>
                </com.google.android.material.textfield.TextInputLayout>

                <TextView
                    android:id="@+id/tvManageCategories"
                    android:text="Spravovat kategorie"
                    android:textColor="#4A148C"
                    android:textStyle="bold"
                    android:padding="8dp"
                    android:gravity="end"
                    android:clickable="true"
                    android:focusable="true"
                    android:background="?attr/selectableItemBackground"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"/>

                <com.google.android.material.textfield.TextInputLayout
                    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="8dp"
                    android:hint="Datum"
                    app:startIconDrawable="@android:drawable/ic_menu_my_calendar"
                    app:startIconTint="#4A148C"
                    app:boxStrokeColor="#4A148C"
                    app:hintTextColor="#4A148C">

                    <com.google.android.material.textfield.TextInputEditText
                        android:id="@+id/etDate"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:focusable="false"
                        android:clickable="true"
                        android:text="Dnes"/>
                </com.google.android.material.textfield.TextInputLayout>

            </LinearLayout>
        </com.google.android.material.card.MaterialCardView>

        <Button
            android:id="@+id/btnSave"
            android:text="Uložit"
            android:textSize="16sp"
            android:textStyle="bold"
            android:layout_marginTop="32dp"
            android:layout_width="0dp"
            android:layout_height="60dp"
            app:backgroundTint="#4A148C"
            app:cornerRadius="12dp"
            app:layout_constraintTop_toBottomOf="@id/cardForm"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"/>

        <Button
            android:id="@+id/btnDelete"
            android:text="Smazat"
            android:textColor="#F44336"
            style="@style/Widget.MaterialComponents.Button.TextButton"
            android:visibility="gone"
            android:layout_marginTop="8dp"
            android:layout_width="0dp"
            android:layout_height="50dp"
            app:layout_constraintTop_toBottomOf="@id/btnSave"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"/>

        <Button
            android:id="@+id/btnCancel"
            android:text="Zrušit"
            android:textColor="#757575"
            style="@style/Widget.MaterialComponents.Button.TextButton"
            android:layout_marginTop="0dp"
            android:layout_marginBottom="40dp"
            android:layout_width="0dp"
            android:layout_height="50dp"
            app:layout_constraintTop_toBottomOf="@id/btnDelete"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"/>

    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView> 
```

b) Fragment AddEditTransactionFragment.kt

Tento fragment bude obsluhovat logiku pro layout výše.

``` import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.fragment.app.viewModels
import androidx.navigation.fragment.findNavController
import com.example.myappbudget.databinding.FragmentAddEditTransactionBinding

class AddEditTransactionFragment : Fragment() {

    private var _binding: FragmentAddEditTransactionBinding? = null
    private val binding get() = _binding!!

    private val viewModel: TransactionViewModel by viewModels()

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentAddEditTransactionBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.btnSave.setOnClickListener {
            saveTransaction()
        }

        binding.btnCancel.setOnClickListener {
            findNavController().popBackStack()
        }
    }

    private fun saveTransaction() {
        val title = binding.etTitle.text.toString()
        val amount = binding.etAmount.text.toString().toDoubleOrNull()
        val category = binding.etCategory.text.toString()
        val type = if (binding.rbExpense.isChecked) "expense" else "income"

        if (title.isBlank() || amount == null || category.isBlank()) {
            // Zobrazit chybu uživateli
            return
        }

        val transaction = Transaction(
            title = title,
            amount = amount,
            category = category,
            date = System.currentTimeMillis(),
            type = type
        )

        viewModel.insert(transaction)
        findNavController().popBackStack() // Vrátit se na předchozí obrazovku
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
} 
```

Tímto způsobem můžete postupně vytvořit všechny obrazovky a funkce vaší aplikace. Tento návod pokrývá základy. Další kroky by zahrnovaly vytvoření DashboardFragment pro zobrazení přehledu, TransactionListFragment pro seznam transakcí a nastavení navigace v nav_graph.xml.

Doufám, že vám tato wiki stránka pomůže
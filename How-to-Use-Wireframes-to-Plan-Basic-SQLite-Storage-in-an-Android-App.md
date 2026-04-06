# How to Plan and Add Basic SQLite Storage to an Android App

## Introduction

SQLite is useful in Android app development when your app needs to store structured, repeatable data such as users, tasks, logs, workouts, or saved records. A database is a better option than simple text files or preferences when the app needs multiple columns of related data and the ability to search, sort, update, or delete records. Android’s official training explains that SQLite is ideal for structured data and is part of the Android platform. ([Android Developers](https://developer.android.com/training/data-storage/sqlite))

This guide explains how to connect **wireframe planning** to **SQLite database design** so classmates can understand not only how to add a database, but also how to plan one correctly before coding starts.

## Why wireframes matter before building a database

Before creating tables or writing SQL, it helps to start with a wireframe. A wireframe shows what screens the app needs, what information appears on each screen, and what the user is expected to enter, view, update, or delete. That matters because the database should support the wireframe, not conflict with it.

For example, if a wireframe shows:

* a Home screen with saved records
* an Add screen with input fields
* a Details screen with editable information
* a Summary screen with filtered or sorted results

then the database needs to store each of those values in a structured way. In practice, the wireframe helps identify:

* what data must be saved
* what fields belong together
* which screens need database reads
* which screens need inserts, updates, or deletes

## Step 1: Start with the wireframe

The first step is to review the app wireframe and identify the data shown on each screen.

Ask these questions:

* What information does the user enter?
* What information is displayed back to the user?
* What information needs to stay after the app closes?
* What data might need to be edited later?
* What data should be deleted if the user removes a record?

### Example

If the app is a workout tracker, the wireframe might show:

* workout name
* duration
* calories burned
* date

Those screen fields suggest a database table with columns for:

* `id`
* `workout_name`
* `duration`
* `calories`
* `date`

This is why wireframes are useful. They help define the database before coding begins.

## Step 2: Decide what belongs in SQLite

Android provides several storage options, including preferences, files, and databases. Preferences are better for simple key-value settings, while databases are better for structured records with multiple fields. ([Android Developers](https://developer.android.com/training/data-storage))

Use SQLite when your app needs:

* repeated entries
* multiple columns of related information
* searching or filtering
* updating individual records
* deleting individual records
* sorting or listing saved data

Use preferences instead when you only need simple items such as:

* dark mode on or off
* notification enabled or disabled
* a saved username
* a default daily limit

## Step 3: Plan the table from the wireframe

After identifying the data, convert it into a table design.

### Example table: workouts

| Column         | Purpose               |
| -------------- | --------------------- |
| `id`           | Unique record ID      |
| `workout_name` | Name of the workout   |
| `duration`     | Time spent exercising |
| `calories`     | Calories burned       |
| `date`         | Date of the workout   |

This step helps you match the app design to the stored data. If the wireframe changes, the database plan may also need to change.

## Step 4: Create a database helper

Android’s SQLite training shows that apps commonly create a helper class to manage database creation and upgrades. That helper extends `SQLiteOpenHelper` and defines methods such as `onCreate()` and `onUpgrade()`. ([Android Developers](https://developer.android.com/training/data-storage/sqlite))

Basic responsibilities of the helper class:

* create the database
* create tables
* manage version changes
* upgrade the schema when needed

### Basic example

```kotlin
class WorkoutDbHelper(context: Context) :
    SQLiteOpenHelper(context, "workouts.db", null, 1) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE workouts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                workout_name TEXT,
                duration INTEGER,
                calories INTEGER,
                date TEXT
            )
            """.trimIndent()
        )
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS workouts")
        onCreate(db)
    }
}
```

## Step 5: Insert data from the app

Once the table exists, the app can insert data from the form shown in the wireframe. Android’s SQLite APIs support inserts through `ContentValues`, which makes it easier to map form values to columns. ([Android Developers](https://developer.android.com/training/data-storage/sqlite))

### Example insert

```kotlin
val db = dbHelper.writableDatabase
val values = ContentValues().apply {
    put("workout_name", "Running")
    put("duration", 30)
    put("calories", 250)
    put("date", "2026-04-06")
}
db.insert("workouts", null, values)
```

This is the step where the wireframe and the database come together. The form fields become stored records.

## Step 6: Read and display saved data

The next step is reading data back from SQLite so it can appear on a list screen, dashboard, or summary screen. Android’s SQLite training uses queries and cursors for this process. ([Android Developers](https://developer.android.com/training/data-storage/sqlite))

### Example query

```kotlin
val db = dbHelper.readableDatabase
val cursor = db.query(
    "workouts",
    arrayOf("id", "workout_name", "duration", "calories", "date"),
    null,
    null,
    null,
    null,
    "date DESC"
)
```

This allows the app to:

* show all records
* sort by date
* display saved entries in a list
* build summary screens from stored results

## Step 7: Update and delete records

If the wireframe includes edit or delete actions, the database needs update and delete support too. SQLite allows that through `update()` and `delete()`. ([Android Developers](https://developer.android.com/training/data-storage/sqlite))

### Example update

```kotlin
val values = ContentValues().apply {
    put("calories", 300)
}
db.update("workouts", values, "id = ?", arrayOf("1"))
```

### Example delete

```kotlin
db.delete("workouts", "id = ?", arrayOf("1"))
```

## Step 8: Test the database while the app runs

Android Studio includes a **Database Inspector** that lets you inspect, query, and modify an app’s databases while the app is running. This is especially useful for checking whether rows are actually being saved the way you expect. ([Android Developers](https://developer.android.com/studio/inspect/database))

This is helpful when teaching classmates because it shows that database testing is not only about code. It is also about confirming that the stored data matches the wireframe and the app’s visible behavior.

## How GCP credits could help with this training

The SQLite training is focused on **local device storage**, so Google Cloud is not required for the basic assignment. However, GCP credits can still help if you want to expand the project after learning the local version.

For example, Google Cloud’s free offer includes free trial credits for new customers, which can be used to test cloud-connected services. ([Google Cloud](https://cloud.google.com/free))

After building the local SQLite version, GCP credits could help you experiment with:

* cloud backup of locally stored records
* syncing app data across devices
* storing reports or exports in the cloud
* building a more advanced version that combines local SQLite storage with cloud features

A good teaching point for classmates is this:

* **SQLite** is strong for local, structured data on the device
* **Google Cloud** can support future expansion if the app later needs syncing, backup, or shared online data

## Common mistakes to avoid

When building SQLite storage from a wireframe, avoid these problems:

* creating tables before deciding what the screens actually need
* storing simple settings in SQLite when preferences would be easier
* forgetting to plan update and delete actions
* not testing what gets saved
* letting the database structure grow messy as the wireframe changes

## Conclusion

SQLite is an important concept in Android development because many apps need structured local data. The best way to understand it is to connect it directly to wireframes. Wireframes help define what data is needed, and SQLite helps store that data in a structured way. Together, they make app planning and development more organized.
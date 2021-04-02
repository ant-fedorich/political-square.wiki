Info for README.md

# Features that used in this project:
Jetpack: 
* ViewModel
* View Binding 
* LiveData
* DataStore - instead of SharedPreferences

DB:
* Room

Kotlin:
* Coroutine, Async
* Flow

ID
* Dagger-Hilt

Testing:
* JUnit
* Mokito, Mockk - for mocking
* Robolectric
* Truth - assertion library from Google

Firebase:
* Database
* Firestore
* Auth
* Analytics
* Crashlytics
* Test Lab

Other:
* Glide
* MotionLayout - for animation

# Strengths of the current project
* MVVM architecture
* Used almost all main Jetpack components
* Hilt DI
* Kotlin

# Weakness of the current project
* Instead of Navigation and fragments, used only activities
* No dark mode
* No landscape mode

# Instruction to Build:
1. Clone project.
2. In constants change DB name DB_NAME: from `PoliticalSquare.db` to `PoliticalSquare-test.db`.
2. Copy `google-service.json` (a test file) from assets to app folder.
3. Build it!

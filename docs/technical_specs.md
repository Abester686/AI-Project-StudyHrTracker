# Technical Specifications
**Project: Study Hours Tracker**

### 1. Programming Language and Tools
The Study Hours Tracker is developed using C++17. CMake is used to compile the application, and the Google Test framework is used for automated testing.

### 2. Data Structure
The program uses a `vector<StudyRecord>` to store student study records dynamically.

Each `StudyRecord` struct contains:
- `string name` — Student's name.
- `string week` — Week of the study record.
- `double hoursCompleted` — Number of hours studied.

A vector was chosen because it allows dynamic storage, efficient access by index, and easy searching and updating of records.

### 3. Data Input and Storage
The application reads 30 student study records from `data/study_hours.csv` using `ifstream`, `getline()`, and `stringstream`.

Records are stored in memory. Any records added or updated during execution are not saved back to the CSV file.

### 4. Main Functions
- `parseRecord()` — Converts a CSV row into a StudyRecord.
- `loadRecords()` — Reads CSV data into a vector.
- `findRecord()` — Searches for a student by name and week.
- `addRecord()` — Adds new records and prevents duplicates.
- `updateHours()` — Updates existing study hours.
- `calculateMissingHours()` — Calculates hours below the weekly 10-hour requirement.
- `calculateFine()` — Calculates fines at $2.50 per missing hour.
- `getLeaderboard()` — Calculates and ranks students by total hours.

### 5. Time Complexity

| Operation | Complexity |
|---|---|
| Access a record by index | O(1) |
| Search for a record | O(n) |
| Add a record with duplicate checking | O(n) |
| Update a record | O(n) |
| Calculate missing hours or fines | O(1) |
| Generate leaderboard | O(n log n) |

### 6. Testing and Code Quality
The project uses Google Test with 21 automated tests covering file reading, searching, adding and updating records, calculations, and leaderboard functionality.

Functions are designed to have individual responsibilities, with helper functions used to organize larger operations. Tests focus on specific behaviors and boundary conditions, including duplicate records, negative hours, and missing records.
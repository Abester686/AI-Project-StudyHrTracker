# AI Chat History — Study Hours Tracker
**CSCI 2270 Design Project | Fall 2026**

The following excerpts are selected from my interactions with ChatGPT during the development of my Study Hours Tracker.

### 1. Project Design and Planning

**My Prompt:**
"Let's start implementing my Study Hours Tracker step by step. Keep it simple: read the CSV and make changes in memory only. Start with the 30-row CSV dataset, StudyRecord struct, and project setup. Explain the code as we go."

**AI Response (excerpt):**
"We're going to build your C++ project one step at a time, starting with the foundation."

### 2. Debugging CSV Loading

**My Prompt:**
"hmmm what am I missing?"

*I provided a screenshot of my compilation errors.*

**AI Response (excerpt):**
"Your `loadRecords()` implementation is inside `StudyTracker.hpp` instead of `StudyTracker.cpp`."

### 3. Implementing a Search Function

**My Prompt:**
"Let's start Step 3 of my Study Hours Tracker. Teach me how to implement findRecord() to search the vector by student name and week, with two Google Tests. Explain the code step by step."

**AI Response (excerpt):**
"This is called a linear search because we examine the vector one element at a time."

### 4. Learning About Google Test and Duplicate Records

**My Prompt:**
"Let's start Step 4 with addRecord(). Show me exactly what to add to StudyTracker.hpp, StudyTracker.cpp, and test_study_tracker.cpp. Explain the code step by step and help me test it before moving to updateHours()."

**AI Response (excerpt):**
"Now let's check whether the function prevents duplicate records."

The AI provided the following Google Test:

```cpp
TEST(StudyTrackerTest, RejectDuplicateRecord) {
    vector<StudyRecord> records = {
        {"Diego", "2026-10-05", 8}
    };

    StudyRecord duplicate = {"Diego", "2026-10-05", 12};

    bool added = addRecord(records, duplicate);

    EXPECT_FALSE(added);
    EXPECT_EQ(records.size(), 1);
}
```

This test checks that a student cannot have two records for the same week, even when the study hours are different. `EXPECT_FALSE()` verifies that the duplicate was rejected, while `EXPECT_EQ()` confirms the vector still contains only one record.
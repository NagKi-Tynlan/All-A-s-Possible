# **Testing Plan — All A’s Possible**

---

## **1\. Overview**

This document outlines the full testing plan for *All A’s Possible*. It covers the game’s user stories, acceptance criteria, manual and automated test cases, and all major boundary and edge testing for the game’s core logic systems. The goal is to ensure all features (saving/loading, customization, tutorials, schedule system, stress system, and assignment scoring) work reliably without crashing or producing invalid states.

---

# **2\. User Stories and Acceptance Criteria**

---

## **User Story 1**

**As a casual player, I want to save my progress so that I can take breaks between playing.**

### **Acceptance Criterion 1**

The player can open a menu and click a “Save Game” button.

* **Requirement(s):**  
   A pause/menu exists, a “Save Game” button is visible, and clicking it saves progress.

* **Purpose:**  
   Confirm the save function works and is accessible.

* **Test Case:**  
   **a) Feature:** Save menu  
   **b) Test:** Open menu, click “Save Game”  
   **c) Expected Result / Behavior:** A confirmation message appears and save data is created or updated  
   **d) Automation Candidate:** Yes (repetitive and rule-based)

---

### **Acceptance Criterion 2**

The next time the player opens the game, they can load their progress.

* **Requirement(s):**  
   Game loads existing save file and restores all progress.

* **Purpose:**  
   Ensure save data loads correctly.

* **Test Case:**  
   **a) Feature:** Load system  
   **b) Test:** Close game, reopen, select “Load Game”  
   **c) Expected Result / Behavior:** Player returns to previous location, stats, and progress  
   **d) Automation Candidate:** Yes (rule-based)

---

---

## **User Story 2**

**As a casual player, I want to customize my character so the game feels personalized.**

### **Acceptance Criterion 1**

At the start of the game the player can customize skin tone, hair, eyes, body, nose, and lips.

* **Requirement(s):**  
   Character creator loads, customization sliders and buttons work.

* **Purpose:**  
   Ensure customization features function without bugs.

* **Test Case:**  
   **a) Feature:** Character creator  
   **b) Test:** Change all customization options  
   **c) Expected Result / Behavior:** Character updates visually without glitches  
   **d) Automation Candidate:** No (visual testing)

---

### **Acceptance Criterion 2**

The player is free to personalize their character however they like.

* **Requirement(s):**  
   No invalid combinations and options do not reset.

* **Purpose:**  
   Validate customization choices persist correctly.

* **Setup:**  
   Start new game and enter customization screen.

* **Test Case:**  
   **a) Feature:** Character customization  
   **b) Test:** Apply multiple customization combinations and confirm  
   **c) Expected Result / Behavior:** Final appearance matches chosen options in gameplay  
   **d) Automation Candidate:** No (visual UI)

---

---

## **User Story 3**

**As a newer player, I want a tutorial so I can learn the basic mechanics and goal of the game.**

### **Acceptance Criterion 1**

There is an optional short but descriptive tutorial available at the start or in the menu.

* **Requirement(s):**  
   A tutorial button appears and loads correctly.

* **Purpose:**  
   Ensure new players can open the tutorial without issues.

* **Test Case:**  
   **a) Feature:** Tutorial  
   **b) Test:** Open tutorial from start menu  
   **c) Expected Result / Behavior:** Tutorial loads and instructions display correctly  
   **d) Automation Candidate:** Maybe (rule-based, light UI)

---

### **Acceptance Criterion 2**

Players can repeat the tutorial as many times as they want and learn basic mechanics.

* **Requirement(s):**  
   Tutorial restarts cleanly every time.

* **Purpose:**  
   Ensure repeated playthroughs do not cause bugs or carry over unintended progress.

* **Setup:**  
   Menu → Tutorial → Exit → Repeat

* **Test Case:**  
   **a) Feature:** Tutorial replay  
   **b) Test:** Restart tutorial multiple times  
   **c) Expected Result / Behavior:** No glitches; tutorial runs clean each time  
   **d) Automation Candidate:** Yes (repetitive)

---

# **3\. Boundary and Edge Testing**

---

## **Boundary / Edge 1: Daily Schedule Slots (0 to 7\)**

* **Requirement(s):**  
   Only index values 0 through 7 are valid.

* **Purpose:**  
   Prevent invalid list indexing from crashing the game.

### **Test Case 1: Upper Boundary**

* **Upper Boundary:** 7

* **Testing Data:** 6, 7, 8

* **Expected Result / Behavior:**  
   6 and 7 are accepted; 8 is rejected with an error message; game does not crash

* **Automation Candidate:** Yes (high-volume)

### **Test Case 2: Lower Boundary**

* **Lower Boundary:** 0

* **Testing Data:** \-1, 0, 1

* **Expected Result / Behavior:**  
   \-1 rejected, 0 and 1 accepted

* **Automation Candidate:** Yes (high-volume)

---

## **Boundary / Edge 2: Stress System (0 to 100\)**

* **Requirement(s):**  
   Stress must always stay within 0 to 100\.

* **Purpose:**  
   Avoid invalid values that break balance.

### **Test Case 1: Upper Boundary**

* **Upper Boundary:** 100

* **Testing Data:** 99, 100, 101

* **Expected Result / Behavior:**  
   Values above 100 are clamped or rejected

* **Automation Candidate:** Yes (rule-based)

### **Test Case 2: Lower Boundary**

* **Lower Boundary:** 0

* **Testing Data:** \-1, 0, 1

* **Expected Result / Behavior:**  
   Negative values clamp to 0; 0 and 1 are valid

* **Automation Candidate:** Yes (rule-based)

---

## **Boundary / Edge 3: Assignment Score Calculation (0 to 100\)**

* **Requirement(s):**  
   Scores must never exceed limits.

* **Purpose:**  
   Keep GPA calculations accurate.

### **Test Case 1: Upper Boundary**

* **Upper Boundary:** 100

* **Testing Data:** 99, 100, 150

* **Expected Result / Behavior:**  
   Values above 100 are clamped or rejected; game must not crash

* **Automation Candidate:** Yes (high-volume)

### **Test Case 2: Lower Boundary**

* **Lower Boundary:** 0

* **Testing Data:** \-1, 0, 1

* **Expected Result / Behavior:**  
   \-1 rejected; 0 and 1 accepted

* **Automation Candidate:** Yes (high-volume)

---

# **4\. Automated Test List**

### **Automated Test Candidates**

* Saving game  
   Recommended: Rule-based

* Loading game  
   Recommended: Rule-based

* Tutorial replay  
   Recommended: Repetitive

* Stress boundary checks  
   Recommended: Rule-based

* Assignment score boundary checks  
   Recommended: High-volume

* Schedule index validation  
   Recommended: High-volume

### **Not Suitable for Automation**

* Character customization

* Visual appearance persistence

* Movement demonstrations in tutorial


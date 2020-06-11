### Front End
  * Initial Customer information (needs to be entered once) `[Customer]`
    * Name
    * DOB (to infer the age)
    * Gender
    * Email
    * Dropdown asking for favorite unit (imperial / metric)
  * Tracked customer information (can be modeled as a `[Measurement/Evaluation]` object)
    * Weight
    * Height

- Model one specific protocol called POLLOCK7-sites
  - Used to measure body fat %
      - Sum of Chest, Axilla, Tricep, Subscapular, Abdominal, Suprailiac and Thigh in mm
      - DOB (to infer the age)
      - Gender

### Flow
- Create a new user
  - Units swap (metric/imperial)
- List of users
- Create an evaluation (protocol) for a specific user
- **Save the data somewhere :eyes:**


---
> **Objectives of mentoring session**  
Functional webapp (not necessarily styled) that can take handle multiple protocols (swap in protocols) and saves the data in a database for reporting.
---

### Backend (TBD)
  - Sqlite

---

### Improvements
- Charts for tracking stuff...
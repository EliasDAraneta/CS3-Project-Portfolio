# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |student1|Represents a student who uses the system to request and manage guidance appointments.|
| 2 |counselor1|Represents a guidance counselor who manages schedules and handles student appointments.|
| 3 |appointment1 |Represents a scheduled guidance session between a student and a counselor, containing its date, time, reason, and status.|
| 4 |schedule1|Represents a counselor's schedule for a specific date, containing available time slots that students can book.|


### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |student1|Requests|appointment1|
| 2 |counselor1|Reserves|schedule1|
| 3 |counselor1|Manages|schedule1|
| 4 |counselor1|Monitors|appointment1|
| 5 |student1|Cancels|appointment1|
| 6 |student1|Checks|schedule1|


---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |User|Serves as the parent class for all system users. It contains common attributes and methods shared by students and guidance counselors.|
| 2 |Student|Represents students who use the system to request and manage guidance appointments. It inherits common information and functions from the User class.|
| 3 |GuidanceCounselor|Represents counselors responsible for handling student appointments and managing their available schedules.|
| 4 |Appointment|Represents a guidance session requested by a student and assigned to a counselor. It stores the appointment details and manages its booking status.|
| 5 |Schedule|Represents a counselor's available dates and time slots. It checks availability and reserves time slots for appointments.|

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** User

**Purpose:**  
Provides common account access and profile management functions for all system users.

#### Attributes

| Attribute | Description |
|---|---|
|user_id|Stores the unique identification number assigned to each user.|
|name|Stores the full name of the user.|

#### Methods

| Method Name | What does it do? |
|---|---|
|login()|Allows users to access the system using their account credentials.|
|view_profile()|Displays the user's basic account information.|

---

### Class No. 2

**Class Name:** Student

**Purpose:**  
Enables students to request guidance appointments and manage their existing bookings.

#### Attributes

| Attribute | Description |
|---|---|
|grade_level|Stores the student's current grade level.|
|section|Stores the student's assigned class section.|

#### Methods

| Method Name | What does it do? |
|---|---|
|request_appointment(counselor_id : String, date : Date, time : Time, reason : String) : void|Allows students to request an appointment by specifying their preferred counselor, date, time, and reason.|
|cancel_appointment(appointment_id : String)|Allows students to request the cancellation of an existing appointment using its identification number.|

---

### Class No. 3

**Class Name:** GuidanceCounselor

**Purpose:**  
Allows counselors to manage their availability and monitor scheduled appointments.

#### Attributes

| Attribute | Description |
|---|---|
|specialization|Stores the counselor's area of expertise or counseling focus.|

#### Methods

| Method Name | What does it do? |
|---|---|
|set_availability(date : Date, time_slots : List<Time>)|Allows counselors to set or update their available dates and time slots.|
|view_appointments()|Displays the appointments assigned to the counselor.|

---

### Class No. 4

**Class Name:** Appointment

**Purpose:**  
Handles the creation, recording, and cancellation of guidance appointments.

#### Attributes

| Attribute | Description |
|---|---|
|appointment_id|Stores the unique identification number assigned to each appointment.|
|date|Stores the scheduled date of the appointment.|
|time|Stores the scheduled time of the appointment.|
|reason|Stores the reason provided by the student for requesting guidance.|
|status|Indicates the current state of the appointment, such as booked or cancelled.|

#### Methods

| Method Name | What does it do? |
|---|---|
| book(counselor : GuidanceCounselor, date : Date, time : Time, reason : String)|Creates and records an appointment with the selected counselor, date, time, and reason.|
|cancel()|Changes the appointment's status to cancelled.|

---

### Class No. 5

**Class Name:** Schedule

**Purpose:**  
Organizes available time slots, checks availability, and prevents scheduling conflicts or double bookings.
#### Attributes

| Attribute | Description |
|---|---|
|date|Stores the date covered by the counselor's schedule.|
|time_slots|Stores the available time slots for that particular date.|

#### Methods

| Method Name | What does it do? |
|---|---|
|check_availability(time : Time)|Checks whether a specific time slot is available for an appointment.|
|reserve_slot(time : Time)|Reserves a selected time slot to prevent other students from booking the same schedule.|

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |User |Inheritance|Student |The Student class inherits the common attributes and methods of the User class, such as user_id, name, login(), and view_profile(). |
| 2 |User |Inheritance|GuidanceCounselor |The GuidanceCounselor class inherits the common attributes and methods of the User class while having its own specialized attributes and methods. |
| 3 |Student |Association|Appointment |A student can request and manage multiple appointments, while each appointment is associated with one student. |
| 4 |GuidanceCounselor |Association|Appointment |A guidance counselor can handle multiple appointments, while each appointment is assigned to one counselor. |
| 5 |GuidanceCounselor |Composition|Schedule |A guidance counselor maintains their own schedules, which contain available dates and time slots. |
| 6 |Appointment |Association|Schedule |An appointment uses a schedule to check availability and reserve a time slot. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.

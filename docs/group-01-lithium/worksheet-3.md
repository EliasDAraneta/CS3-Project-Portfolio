# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| User | A general user of the system | Serves as the parent class for students and guidance counselors, containing shared information and functions. |
| Student | A student who uses the system to request guidance appointments. | Allows students to book, view, and cancel appointments. |
| GuidanceCounselor | A counselor who handles student appointments. | Allows counselors to manage their availability and view scheduled appointments. |
| Appointment | A scheduled or requested counseling session. | Stores appointment details, including the student, counselor, date, time, and status. |
| Schedule | A counselor's available dates and time slots.  | Helps manage availability and prevent scheduling conflicts. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| User → Student (Inheritance) | The Student class inherits common attributes and methods from the User class. |
| User → GuidanceCounselor (Inheritance) | The GuidanceCounselor class inherits common attributes and methods from the User class. |
| Student ↔ Appointment (Association)  | Students interact with appointments by requesting, viewing, and cancelling them.  |
| GuidanceCounselor ↔ Appointment (Association) | Counselors manage multiple appointments, which can exist independently of the counselor object. |
| GuidanceCounselor ◆ Schedule (Composition)  | Each counselor owns a schedule that is directly associated with their availability.  |
| Appointment ↔ Schedule (Association) | An appointment uses a schedule to check availability and reserve a time slot. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

  The Guidance Appointment Management System uses five classes that work together to organize the appointment process. The User class serves as the parent class of Student and GuidanceCounselor, allowing them to inherit common attributes and methods. Students can request and manage appointments through the Appointment class, while guidance counselors manage their schedules through the Schedule class. The system connects students with available counselors, automatically reserves selected time slots, and maintains organized appointment records to make the guidance appointment process more efficient. 


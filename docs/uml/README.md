# UML Diagrams: Clinic Appointment Booking System

| # | Diagram | What it shows |
|---|---------|---------------|
| 1 | [Use case](1-use-case-diagram.png) | The three actors (Patient, Doctor, Administrator) and what each one can do in the system |
| 2 | [Class diagram: domain model](2-class-diagram-domain-model.png) | Patient, Doctor, Appointment and Schedule, with their attributes, methods and multiplicities |
| 3 | [Class diagram: system architecture](3-class-diagram-system-architecture.png) | How the app is layered: App → controllers → ClinicRepository → DataLink → SQLite |
| 4 | [Sequence diagram: booking an appointment](4-sequence-diagram-book-appointment.png) | The calls made when a user books, including the checks before the appointment is saved |
| 5 | [State machine: appointment](5-state-machine-appointment.png) | How an appointment moves through Requested → Validating → Booked / Rejected → Cancelled |

The diagrams follow the current appointments table: each appointment has its own `AppointmentId`, so a patient can have more than one appointment, and `UNIQUE(DocId, Date, Time)` stops a doctor from being double-booked.

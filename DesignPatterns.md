Let me go through each one.

---

## 1. Singleton — "The Ministry of Health"

**Real life:** Imagine the Ministry of Health in Egypt. There is exactly ONE ministry. Every hospital, every doctor, every patient registration goes through it. You can't have two ministries running at the same time — that would be chaos. No matter who asks "where is the ministry?", they all get directed to the same one building.

**In our clinic:** `ClinicSystem` is that ministry. There should only ever be ONE `ClinicSystem` object running. It holds the master lists of all patients, all doctors, all appointments, all packages. If you accidentally created two `ClinicSystem` objects, one might have Dr. Ahmed registered and the other doesn't — total chaos. So we make the constructor private and force everyone to go through `getInstance()` which always returns the same single object.

```
ClinicSystem.getInstance() → always the same one object
```

---

## 2. Observer — "WhatsApp Group Notifications"

**Real life:** You're in a WhatsApp group called "Family". Whenever someone sends a message, everyone in the group gets notified automatically. The group doesn't care who specifically is in it — it just knows "notify everyone subscribed." You can join or leave the group at any time.

**In our clinic:** When an appointment gets booked, cancelled, or rescheduled, both the Patient AND the Doctor need to be notified. Instead of writing:

```
// BAD - hardcoded
patient.notify("your appointment was cancelled")
doctor.notify("your appointment was cancelled")
```

We use Observer. `NotificationService` is the WhatsApp group. `Patient` and `Doctor` are members of the group. When something happens to an appointment, `NotificationService` calls `notifyObservers()` and everyone subscribed automatically gets their `update()` called. Tomorrow if you want to also notify an admin or a pharmacy — you just add them to the group, no other code changes.

---

## 3. Strategy — "How You Want to Pay at a Restaurant"

**Real life:** You finish your meal at a restaurant. The waiter asks "how would you like to pay?" You can say cash, Visa card, or Vodafone Cash. The restaurant doesn't care which — it just needs the payment to go through. You decide at the moment of paying, not when you walked in.

**In our clinic:** Patients can pay for appointments, packages, and prescriptions using wallet, credit card, or COD. Without Strategy, the code would look like:

```java
// BAD
if (paymentMethod == WALLET) { ... }
else if (paymentMethod == CREDIT_CARD) { ... }
else if (paymentMethod == COD) { ... }
```

That's a mess — every time a new payment method is added you have to find every if-statement and edit it. With Strategy, `PaymentStrategy` is the "payment slot" at the restaurant. At runtime the patient plugs in whichever one they want — `WalletPayment`, `CreditCardPayment`, or `CODPayment` — and the system just calls `pay()` without caring which one it is.

---

## 4. Command — "The Ticket System at a Hospital Reception"

**Real life:** You walk into a hospital. You go to the reception and say "I want to book an appointment with Dr. Ahmed on Monday at 10am." The receptionist writes this down on a ticket and passes it to the scheduling office. The scheduling office executes it. Later, if there's a mistake, the receptionist can pull the ticket back and undo it. Crucially — the receptionist doesn't need to know HOW to actually schedule appointments. They just handle the tickets.

**In our clinic:** Booking, cancelling, and rescheduling appointments are complex actions that need to be tracked and potentially undone. Without Command:

```java
// BAD - the Patient class does everything itself
patient.bookAppointment() // Patient knows too much
```

With Command, each action becomes a "ticket" (a Command object):
- `BookAppointmentCommand` — the ticket for booking
- `CancelAppointmentCommand` — the ticket for cancelling (also handles the refund)
- `RescheduleAppointmentCommand` — the ticket for rescheduling

`AppointmentInvoker` is the receptionist who holds the ticket history and can call `undoLast()` if needed. The Patient doesn't need to know the mechanics — they just hand a command to the invoker and it gets executed. This also means if a Doctor cancels an appointment (Req 45), it goes through the same `CancelAppointmentCommand` regardless of who initiated it.

---

## Summary in one line each:

| Pattern | One line |
|---|---|
| **Singleton** | One `ClinicSystem` to rule them all — like one Ministry of Health |
| **Observer** | Auto-notify Patient and Doctor when appointments change — like a WhatsApp group |
| **Strategy** | Swap payment method at runtime — like choosing cash or card at checkout |
| **Command** | Wrap booking/cancelling/rescheduling into trackable, undoable tickets — like hospital reception tickets |

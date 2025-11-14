# Practical No. 8: State Chart Diagram for Hospital Management System

## **Title:**

Design of State Chart Diagram for Hospital Management System

## **Aim:**

To study and design the State Chart Diagram for the Hospital Management
System.

------------------------------------------------------------------------

## **Theory**

A **State Chart Diagram** (State Machine Diagram) shows the **different
states of an object** and the **transitions** between those states
during its lifecycle.\
It is mainly used to model **dynamic behavior** of a system.

A State Chart Diagram represents the different states an object goes through during its lifecycle. It shows transitions between states based on events or conditions. In a Hospital Management System, a patient may move through states like Registered, Waiting, Under Diagnosis, Testing, Treatment, Billing, and Discharged. This diagram helps understand the event-driven behavior of objects. It is useful for modeling systems that react to internal or external triggers.

### **Purpose of State Chart Diagram**

-   To represent object behavior over time\
-   To identify possible states and events\
-   To show transitions triggered by events\
-   To model reactive systems

------------------------------------------------------------------------

## **Example: Patient Object States**

1.  **Registered** -- Patient enters hospital\
2.  **Waiting** -- Patient waits for doctor\
3.  **Under Diagnosis** -- Doctor examines patient\
4.  **Tests Ordered** -- Lab tests requested\
5.  **Treatment** -- Patient receives treatment/prescription\
6.  **Discharged** -- Patient leaves hospital

### **Events / Transitions**

-   Registration → Waiting (Patient checked in)\
-   Waiting → Under Diagnosis (Doctor calls patient)\
-   Under Diagnosis → Tests Ordered (Doctor requests lab test)\
-   Tests Ordered → Treatment (Lab report ready & reviewed)\
-   Treatment → Discharged (Bill generated & medicine given)

------------------------------------------------------------------------

## **State Chart Diagram (Hospital Management System)**

> *(Use this reference diagram and draw it in your manual)*

![State Chart
Diagram](https://creately.com/diagram/example/ihd1h1v7/state-chart-diagram-hospital-management-system)

------------------------------------------------------------------------

## **Conclusion**

Thus, the State Chart Diagram for the Hospital Management System was
studied and designed successfully.

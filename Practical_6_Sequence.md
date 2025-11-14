# Practical No. 6: Sequence Diagram for Hospital Management System

## **Title:**

Design of Sequence Diagram for Hospital Management System

## **Aim:**

To study and design the Sequence Diagram for the Hospital Management
System.

------------------------------------------------------------------------

## **Theory**

A **Sequence Diagram** is a UML diagram that shows how objects interact
with each other\
**in a time-ordered sequence of messages**.\
It represents the communication flow between actors and system
components.

A Sequence Diagram shows the time-based interaction between objects in a system. It displays the order of messages exchanged to complete a specific operation. In the hospital system, objects like patient, receptionist, doctor, lab, pharmacy, and billing interact through functions like register(), test(), report(), and bill(). It helps understand the runtime behavior of the system. Sequence diagrams are useful for modeling communication flow.

### **Purpose of Sequence Diagram**

-   To visualize the order of interactions\
-   To show how processes operate in sequence\
-   To represent object-to-object communication\
-   To understand runtime behavior of the system

------------------------------------------------------------------------

## **Main Lifelines (Objects) in Hospital Management System**

-   Patient\
-   Reception\
-   Doctor\
-   Laboratory\
-   Pharmacy\
-   Billing System\
-   Database (optional)

------------------------------------------------------------------------

## **Typical Sequence Flow**

1.  Patient requests registration\
2.  Reception registers patient\
3.  Reception sends patient details to Doctor\
4.  Doctor examines the patient\
5.  Doctor requests lab test (if needed)\
6.  Lab performs test and sends report back\
7.  Doctor provides diagnosis & prescription\
8.  Patient collects medicine from Pharmacy\
9.  Pharmacy sends billing info\
10. Billing system generates final bill

------------------------------------------------------------------------

## **Sequence Diagram (Hospital Management System)**

> *(Use this reference diagram and draw it in your manual)*

![Sequence
Diagram](https://creately.com/diagram/example/jqkdkh8v5/sequence-diagram-hospital-management-system)

------------------------------------------------------------------------

## **Conclusion**

Thus, the Sequence Diagram for the Hospital Management System was
studied and designed successfully.

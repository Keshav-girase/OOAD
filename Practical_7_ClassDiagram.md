# Practical No. 7: Class Diagram for Hospital Management System

## **Title:**

Design of Class Diagram for Hospital Management System

## **Aim:**

To study and design the Class Diagram for the Hospital Management
System.

------------------------------------------------------------------------

## **Theory**

A **Class Diagram** is a UML structural diagram that represents the
static view of a system.\
It shows the **classes**, their **attributes**, **methods**, and
**relationships** between them.


A Class Diagram is a UML structural diagram that represents the static architecture of a system. It shows classes along with their attributes, methods, and relationships such as association, aggregation, and inheritance. In a Hospital Management System, classes like Patient, Doctor, Appointment, LabReport, Pharmacy, and Billing are used. Class diagrams help in designing object-oriented systems and understanding how data and operations are organized. They form the blueprint for coding and system structure.

### **Purpose of Class Diagram**

-   To visualize the structure of the system\
-   To define object properties and functions\
-   To show associations among system components\
-   To support implementation using OOP concepts

------------------------------------------------------------------------

## **Main Classes in Hospital Management System**

-   **Patient**
    -   Attributes: patientId, name, age, address, contact\
    -   Methods: register(), viewReport()
-   **Doctor**
    -   Attributes: doctorId, name, specialty\
    -   Methods: diagnose(), prescribe()
-   **Appointment**
    -   Attributes: appointmentId, date, time\
    -   Methods: book(), cancel()
-   **LabReport**
    -   Attributes: reportId, testType, result\
    -   Methods: generateReport()
-   **Pharmacy**
    -   Attributes: medicineId, stock\
    -   Methods: dispenseMedicine()
-   **Billing**
    -   Attributes: billId, amount\
    -   Methods: generateBill()
-   **Admin**
    -   Attributes: adminId, username\
    -   Methods: updateRecords()

------------------------------------------------------------------------

## **Relationships**

-   Patient **books** Appointment\
-   Doctor **checks** Patient\
-   Doctor **requests** LabReport\
-   Pharmacy **provides** medicine to Patient\
-   Billing **generates bill** for Patient\
-   Admin **manages** system records

------------------------------------------------------------------------

## **Class Diagram (Hospital Management System)**

> *(Use this reference diagram and draw it in your manual)*

![Class
Diagram](https://creately.com/diagram/example/iil7kq6j3/class-diagram-hospital-management-system)

------------------------------------------------------------------------

## **Conclusion**

Thus, the Class Diagram for the Hospital Management System was studied
and designed successfully.

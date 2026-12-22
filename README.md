# Python

import json
import os

FILE_NAME = "patients.json"


def load_patients():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as file:
            return json.load(file)
    return []


def save_patients():
    with open(FILE_NAME, "w") as file:
        json.dump(patients, file, indent=4)


patients = load_patients()


def add_patient():
    patient_id = input("Enter Patient ID: ")

    if any(p["id"] == patient_id for p in patients):
        print("Patient ID already exists!")
        return

    name = input("Enter Patient Name: ")
    age = int(input("Enter Age: "))
    disease = input("Enter Disease: ")
    doctor = input("Enter Doctor Name: ")

    patient = {
        "id": patient_id,
        "name": name,
        "age": age,
        "disease": disease,
        "doctor": doctor
    }

    patients.append(patient)
    save_patients()

    print("Patient added successfully!")


def display_patients():
    if not patients:
        print("No patient records found!")
        return

    for p in patients:
        print("\n-------------------------")
        print("Patient ID:", p["id"])
        print("Name:", p["name"])
        print("Age:", p["age"])
        print("Disease:", p["disease"])
        print("Doctor:", p["doctor"])


def search_patient():
    patient_id = input("Enter Patient ID: ")

    for p in patients:
        if p["id"] == patient_id:
            print("\nPatient Found!")
            print(p)
            return

    print("Patient not found!")


def update_patient():
    patient_id = input("Enter Patient ID: ")

    for p in patients:
        if p["id"] == patient_id:
            p["name"] = input("Enter New Name: ")
            p["age"] = int(input("Enter New Age: "))
            p["disease"] = input("Enter New Disease: ")
            p["doctor"] = input("Enter New Doctor: ")

            save_patients()
            print("Patient updated successfully!")
            return

    print("Patient not found!")


def delete_patient():
    patient_id = input("Enter Patient ID: ")

    for p in patients:
        if p["id"] == patient_id:
            patients.remove(p)
            save_patients()
            print("Patient deleted successfully!")
            return

    print("Patient not found!")


def generate_bill():
    patient_id = input("Enter Patient ID: ")

    for p in patients:
        if p["id"] == patient_id:
            consultation = float(input("Consultation Fee: "))
            medicine = float(input("Medicine Fee: "))
            room = float(input("Room Charges: "))

            total = consultation + medicine + room

            print("\n========== PATIENT BILL ==========")
            print("Patient Name:", p["name"])
            print("Consultation Fee:", consultation)
            print("Medicine Fee:", medicine)
            print("Room Charges:", room)
            print("----------------------------------")
            print("Total Amount: Rs.", total)
            print("==================================")
            return

    print("Patient not found!")


def main():
    while True:
        print("\n================================")
        print("      HOSPITAL MANAGEMENT")
        print("================================")
        print("1. Add Patient")
        print("2. Display Patients")
        print("3. Search Patient")
        print("4. Update Patient")
        print("5. Delete Patient")
        print("6. Generate Bill")
        print("7. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_patient()
        elif choice == "2":
            display_patients()
        elif choice == "3":
            search_patient()
        elif choice == "4":
            update_patient()
        elif choice == "5":
            delete_patient()
        elif choice == "6":
            generate_bill()
        elif choice == "7":
            print("Thank you for using the system!")
            break
        else:
            print("Invalid choice! Try again.")


if __name__ == "__main__":
    main()

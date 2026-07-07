# inheritance
# Parent class
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display_info(self):
        print("Name:", self.name, "| Age:", self.age)

# Child class 1
class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    def enroll_course(self):
        print(self.name, "has enrolled in a course.")

# Child class 2
class Lecturer(Person):
    def __init__(self, name, age, employee_id):
        super().__init__(name, age)
        self.employee_id = employee_id

    def teach_course(self):
        print(self.name, "is teaching a course.")

    # Overriding display_info
    def display_info(self):
        super().display_info()
        print("Employee ID:", self.employee_id)

# Creating objects and running the code
student1 = Student("Agyemang", 12, "S123")
student1.display_info()
student1.enroll_course()


lecturer1 = Lecturer("Dr. Smith", 45, "L987")
lecturer1.display_info()
lecturer1.teach_course()

# Homework 3: TypeScript Programming Practice with Modules
## Create a file `models.ts` and define:
* An enum GradeLevel with values: Undergraduate, Graduate, PhD.
* An interface Student with:
``` JavaScript
id: number
name: string
email?: string (optional)
grades: number[]
level: GradeLevel
```
* An interface GraduateStudent that extends Student with an extra field `advisor: string`
## Create a file `studentUtils.ts`:
* Import Student, GraduateStudent.
* Write a function calculateAverage(student: Student): number that returns the average grade.
* Write a function printStudentInfo(student: Student | GraduateStudent): void that:
* Prints the student’s name and average grade.
* If the student is a GraduateStudent, also prints the advisor’s name.
## Create `utils.ts`:
* Write a generic function identity<T>(value: T): T that returns the input unchanged.
* Write a generic function filterArray<T>(arr: T[], predicate: (item: T) => boolean): T[].

## Main Program in `main.ts`:
* Import everything from the other files.
* Create an array of 3 students (mixed Student and GraduateStudent).
* map → to get names only.
* reduce → to calculate class average grade.
* filterArray → to filter high-performing students.
* Call printStudentInfo() for each student.

## Submit your source code
using System;
using System.Collections.Generic;
using System.Linq;

namespace Module3Demo
{
    // Assume this class was provided in the .txt file
    public class Student
    {
        public string Name { get; set; }
        public int Id { get; set; }
        private List<int> grades;

        public Student(string name, int id)
        {
            Name = name;
            Id = id;
            grades = new List<int>();
        }

        public void AddGrade(int grade)
        {
            if (grade < 0 || grade > 100)
            {
                throw new ArgumentException("Grade must be between 0 and 100.");
            }

            grades.Add(grade);
        }

        public double CalculateAverage()
        {
            if (grades.Count == 0)
                return 0;

            return grades.Average();
        }

        public override string ToString()
        {
            return $"Student: {Name}, ID: {Id}, Average Grade: {CalculateAverage():F2}";
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                // Creating an instance of the Student class
                Student student1 = new Student("Alice", 1001);

                // Using methods from the class
                student1.AddGrade(85);
                student1.AddGrade(92);
                student1.AddGrade(78);

                Console.WriteLine(student1);

                // Creating multiple objects using a List
                List<Student> students = new List<Student>
                {
                    student1,
                    new Student("Bob", 1002),
                    new Student("Charlie", 1003)
                };

                students[1].AddGrade(88);
                students[1].AddGrade(90);

                students[2].AddGrade(70);
                students[2].AddGrade(75);

                // Using LINQ to find highest average
                var topStudent = students
                    .OrderByDescending(s => s.CalculateAverage())
                    .First();

                Console.WriteLine($"\nTop Student: {topStudent.Name} with average {topStudent.CalculateAverage():F2}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
            }

            Console.ReadLine();
        }
    }
}

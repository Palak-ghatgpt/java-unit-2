import java.util.*;
import java.util.stream.*;

class Employee {
    private String name;
    private double salary;
    public Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
    public String getName() { return name; }
    public double getSalary() { return salary; }
    @Override
    public String toString() {
        return "Employee{name='" + name + "', salary=" + salary + "}";
    }
}

public class SortEmployees {
    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
            new Employee("John", 50000),
            new Employee("Jane", 60000),
            new Employee("Jack", 40000),
            new Employee("John", 45000)
        );
      }
import java.util.*;
import java.util.stream.*;

class Student {
    private String name;
    private int age;
    private double grade;
    public Student(String name, int age, double grade) {
        this.name = name;
        this.age = age;
        this.grade = grade;
    }
    public String getName() { return name; }
    public int getAge() { return age; }
    public double getGrade() { return grade; }
    @Override
    public String toString() {
        return "Student{name='" + name + "', age=" + age + ", grade=" + grade +"}";
    }
}

public class FilterSortStudents {
    public static void main(String[] args) {
        List<Student> students = Arrays.asList(
            new Student("Alice", 20, 85.5),
            new Student("Bob",   22, 72.0),
            new Student("Charlie", 20, 90.0),
            new Student("David", 21, 65.0)
        );
        }
import java.util.*;
import java.util.stream.*;

class Product {
    private int id;
    private String name;
    private String category;
    private double price;
    public Product(int id, String name, String category, double price) {
        this.id = id;
        this.name = name;
        this.category = category;
        this.price = price;
    }
    public int getId() { return id; }
    public String getName() { return name; }
    public String getCategory() { return category; }
    public double getPrice() { return price; }
    @Override
    public String toString() {
        return "Product{id=" + id + ", name='" + name + "', category='" + category + "', price=" + price +"}";
    }
}

public class ProductStreamOps {
    public static void main(String[] args) {
        List<Product> products = Arrays.asList(
            new Product(1, "Laptop",     "Electronics", 1200),
            new Product(2, "Phone",      "Electronics", 800),
            new Product(3, "Desk",       "Furniture",    300),
            new Product(4, "Chair",      "Furniture",    150),
            new Product(5, "Headphones", "Electronics", 200)
        );
}

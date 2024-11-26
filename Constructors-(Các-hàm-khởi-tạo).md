# 1. Constructor (Hàm khởi tạo)
- `Constructor` là một phương thức đặc biệt được sử dụng để khởi tạo các đối tượng. Ưu điểm của constructor là nó được gọi khi một đối tượng của lớp được tạo ra. Nó có thể được sử dụng để thiết lập các giá trị ban đầu cho các trường.

Ví dụ tạo một hàm khởi tạo
```csharp
class Cat
{
    public string color; //Create a field
    
    //Create a class constructor
    public Cat()
    {
        color = "white"; // set the initial value for color
    }
     static void Main(string[] args)
    {
        Cat myCat = new Cat();  // Create an object of the Cat Class (this will call the constructor)
        Console.WriteLine(myCat.color);  // Print the value of model
    }
}
```
# 2. Constructor Parameters (Hàm khởi tạo có tham số)
- Các hàm khởi tạo cũng có thể sử dụng tham số để khởi tạo cho các trường.

Ví dụ tạo một hàm khởi tạo có tham số
```csharp
class Cat
{
    public string color; //Create a field
    
    //Create a class constructor with a parameter
    public Cat(string _color)
    {
        color = _color;
    }
     static void Main(string[] args)
    {
        Cat myCat = new Cat("white");  // Create an object of the Cat Class (this will call the constructor)
        Console.WriteLine(myCat.color);  // Print the value of model
    }
}
```

Ví dụ hàm khởi tạo có nhiều tham số hơn

```csharp
class Cat
{
    public string color; //Create a field
    public int weight;
    
    //Create a class constructor with a parameter
    public Cat(string _color, int _weight)
    {
        color = _color;
        weight = _weight;
    }
     static void Main(string[] args)
    {
        Cat myCat = new Cat("white", 3);  // Create an object of the Cat Class (this will call the constructor)
        Console.WriteLine($"color = {myCat.color}, weight = {myCat.weight}");  // Print the value of model
    }
}
```

||Previous page|Next page|
|--------|---------|---------|
|[OOP page](https://github.com/unity-learn/basic-csharp-for-unity/wiki/C%23-OOP)|[Class members](https://github.com/unity-learn/basic-csharp-for-unity/wiki/Class-members-(Th%C3%A0nh-vi%C3%AAn-l%E1%BB%9Bp)))|[Constructors](https://github.com/unity-learn/basic-csharp-for-unity/wiki/Constructors-(C%C3%A1c-h%C3%A0m-kh%E1%BB%9Fi-t%E1%BA%A1o))|
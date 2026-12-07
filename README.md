private bool isAvailable = true;

public Book(string title, string author, string isbn)
{
    Title = title;
    Author = author;
    ISBN = isbn;
}

public void BorrowBook()
{
    if (isAvailable)
    {
        isAvailable = false;
        Console.WriteLine(Title + " kitabi goturuldu.");
    }
    else
    {
        Console.WriteLine(Title + " kitabi artiq goturulub.");
    }
}

public void ReturnBook()
{
    isAvailable = true;
    Console.WriteLine(Title + " kitabi qaytarildi.");
}

public void ShowInfo()
{
    string status;

    if (isAvailable)
        status = "Movcuddur";
    else
        status = "Goturulub";

    Console.WriteLine("Kitab: " + Title);
    Console.WriteLine("Muellif: " + Author);
    Console.WriteLine("ISBN: " + ISBN);
    Console.WriteLine("Status: " + status);
    Console.WriteLine();
}

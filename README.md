using System;
using System.Collections.Generic;

// ===== Продукт =====
public class Outfit
{
    public string Top { get; set; }      // верх
    public string Bottom { get; set; }   // низ
    public string Shoes { get; set; }    // обувь
    public string Accessory { get; set; } // аксессуар
    public string Season { get; set; }   // сезон

    public void Show()
    {
        Console.WriteLine($"Сезон: {Season}");
        Console.WriteLine($"Верх: {Top}");
        Console.WriteLine($"Низ: {Bottom}");
        Console.WriteLine($"Обувь: {Shoes}");
        Console.WriteLine($"Аксессуар: {Accessory}");
        Console.WriteLine("---");
    }
}

// ===== Интерфейс строителя =====
public interface IOutfitBuilder
{
    IOutfitBuilder SetTop(string top);
    IOutfitBuilder SetBottom(string bottom);
    IOutfitBuilder SetShoes(string shoes);
    IOutfitBuilder SetAccessory(string accessory);
    IOutfitBuilder SetSeason(string season);
    Outfit Build();
}

// ===== Абстрактный класс-заготовка =====
public abstract class OutfitBuilder : IOutfitBuilder
{
    protected Outfit _outfit = new Outfit();

    public IOutfitBuilder SetTop(string top)
    {
        _outfit.Top = top;
        return this;
    }

    public IOutfitBuilder SetBottom(string bottom)
    {
        _outfit.Bottom = bottom;
        return this;
    }

    public IOutfitBuilder SetShoes(string shoes)
    {
        _outfit.Shoes = shoes;
        return this;
    }

    public IOutfitBuilder SetAccessory(string accessory)
    {
        _outfit.Accessory = accessory;
        return this;
    }

    public IOutfitBuilder SetSeason(string season)
    {
        _outfit.Season = season;
        return this;
    }

    public Outfit Build()
    {
        return _outfit;
    }
}

// ===== Конкретные строители =====

// 1. Официальная одежда
public class FormalWearBuilder : OutfitBuilder
{
    public FormalWearBuilder()
    {
        _outfit = new Outfit
        {
            Top = "Белая рубашка",
            Bottom = "Черные брюки",
            Shoes = "Классические туфли",
            Accessory = "Галстук",
            Season = "Всесезонно"
        };
    }
}

// 2. Спортивная одежда
public class SportsWearBuilder : OutfitBuilder
{
    public SportsWearBuilder()
    {
        _outfit = new Outfit
        {
            Top = "Футболка",
            Bottom = "Спортивные штаны",
            Shoes = "Кроссовки",
            Accessory = "Повязка на голову",
            Season = "Лето"
        };
    }
}

// 3. Дополнительно: зимняя одежда
public class WinterWearBuilder : OutfitBuilder
{
    public WinterWearBuilder()
    {
        _outfit = new Outfit
        {
            Top = "Пуховик",
            Bottom = "Термобелье",
            Shoes = "Зимние ботинки",
            Accessory = "Шарф и шапка",
            Season = "Зима"
        };
    }
}

// ===== Директор (управляет процессом) =====
public class OutfitDirector
{
    private IOutfitBuilder _builder;

    public OutfitDirector(IOutfitBuilder builder)
    {
        _builder = builder;
    }

    public void ChangeBuilder(IOutfitBuilder builder)
    {
        _builder = builder;
    }

    public Outfit CreateDefaultOutfit()
    {
        return _builder.Build();
    }

    public Outfit CreateCustomOutfit(string top, string bottom, string shoes, string accessory, string season)
    {
        return _builder
            .SetTop(top)
            .SetBottom(bottom)
            .SetShoes(shoes)
            .SetAccessory(accessory)
            .SetSeason(season)
            .Build();
    }
}

// ===== Проверка работы =====
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== Паттерн Builder - Одежда ===\n");

        // 1. Официальная одежда
        var formalBuilder = new FormalWearBuilder();
        var director = new OutfitDirector(formalBuilder);
        Outfit formal = director.CreateDefaultOutfit();
        Console.WriteLine("Официальный стиль:");
        formal.Show();

        // 2. Спортивная одежда
        var sportsBuilder = new SportsWearBuilder();
        director.ChangeBuilder(sportsBuilder);
        Outfit sports = director.CreateDefaultOutfit();
        Console.WriteLine("Спортивный стиль:");
        sports.Show();

        // 3. Кастомный наряд
        var customBuilder = new WinterWearBuilder();
        director.ChangeBuilder(customBuilder);
        Outfit custom = director.CreateCustomOutfit(
            "Кожаная куртка",
            "Джинсы",
            "Ботинки",
            "Часы",
            "Осень"
        );
        Console.WriteLine("Кастомный наряд:");
        custom.Show();

        Console.ReadKey();
    }
}

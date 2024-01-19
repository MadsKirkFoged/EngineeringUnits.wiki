**Your options for creating units not already in [EngineeringUnits](https://github.com/MadsKirkFoged/EngineeringUnits):**

1) Create a new Issue and ask for your new unit to be added.
2) Create a Pull request where you already have added the units yourself
3) Add the units in your own project

##  Adding a new unit into EngineeringUnits

Fork a new version of EngineeringUnits and download a clone of it.
Go to the `CodeGen` project

![image](https://github.com/MadsKirkFoged/EngineeringUnits/assets/59911929/50188e10-3038-4dc7-875d-42096fa997de)


Insert the name of your new unit into `GetListOfCombinedUnits()`:

![image](https://github.com/MadsKirkFoged/EngineeringUnits/assets/59911929/b8735e73-3fdc-431f-88f5-cf5dd9205f9b)

Your new unit has been added to EngineeringUnits-> CombinedUnits -> 'NameOfYourUnit'

![image](https://github.com/MadsKirkFoged/EngineeringUnits/assets/59911929/cebb0d08-301a-4357-8f72-bd5eadd422d0)

In the newly created folder open the file named `YourUnitEnum.cs`

Now it is time to add the quantities of your unit.
Here I would get inspiration from other units already added.

example the `EnergyCostUnit`:


    public static readonly EnergyCostUnit SI = new(CostUnit.SI, EnergyUnit.SI);
    public static readonly EnergyCostUnit DollarPerJoule = new(CostUnit.USDollar, EnergyUnit.Joule);
    public static readonly EnergyCostUnit DollarPerKilojoule = new(CostUnit.USDollar, EnergyUnit.Kilojoule);
    public static readonly EnergyCostUnit DollarPerMegajoule = new(CostUnit.USDollar, EnergyUnit.Megajoule);
    public static readonly EnergyCostUnit DollarPerGigajoule = new(CostUnit.USDollar, EnergyUnit.Gigajoule);
    public static readonly EnergyCostUnit DollarPerKilowattHour = new(CostUnit.USDollar, EnergyUnit.KilowattHour);
    public static readonly EnergyCostUnit DollarPerMegawattHour = new(CostUnit.USDollar, EnergyUnit.MegawattHour);

    public EnergyCostUnit(CostUnit cost, EnergyUnit energy)
    {
        var localUnit = cost / energy;
        var localSymbol = $"{cost}/{energy}";

        Unit = new UnitSystem(localUnit, localSymbol);
    }

It can be created by combining `EnergyUnit` and `CostUnit`
Now you have to work out how to combine other units into your new unit

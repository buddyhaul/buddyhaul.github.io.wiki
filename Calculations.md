

```swift
  enum CalculationValues: Double {
        case DepreciationPerKM = 0.31
        case FuelCostPerKM = 0.3870 //Change me! to reflect current pummp price
        case MaintainceCostPermKM = 0.1681
        case FinancingPerHr = 0.13
        case InsurancePerHr = 0.57
        case AdminCostPerHr = 0.17
        case ProfServicesPerHr = 0.34
        case OfficeSuppliesPerHr = 0.29
        case TelecomCostPerHr = 0.41
        case BankChargesPerHr = 0.14
        case DriverLabourCostPerHr = 35
        case HelperLaboutCostPerHr = 20
    }
    /*
    *Hours -> Total number of hours user needs help for (default value = 1)
    * Travel time calculated using the google api maps distance matrix. (seconds / 3600 rounded to the closest two digit)
    */
    func calculateEstimatedCost(completionHandler: (Double) -> ()) -> (){
    
        let depreciation = CalculationValues.DepreciationPerKM.rawValue * totalDistance
        let fuelCost = CalculationValues.FuelCostPerKM.rawValue * totalDistance
        let maintaince = CalculationValues.MaintainceCostPermKM.rawValue * totalDistance
        let financing = CalculationValues.FinancingPerHr.rawValue *  travelTimeHrs
        let insurance = CalculationValues.InsurancePerHr.rawValue * (hours + travelTimeHrs)
        let admin = CalculationValues.AdminCostPerHr.rawValue * (hours + travelTimeHrs)
        let profservices = CalculationValues.ProfServicesPerHr.rawValue * hours
        let officeSupplies = CalculationValues.OfficeSuppliesPerHr.rawValue * hours
        let telecom = CalculationValues.TelecomCostPerHr.rawValue * (hours + travelTimeHrs)
        let bankCharges = CalculationValues.BankChargesPerHr.rawValue * (hours + travelTimeHrs)
        let driverLabour = CalculationValues.DriverLabourCostPerHr.rawValue * hours
        var helpersCost = Double()
        if(helpers != 0){
            helpersCost = helpers *  (CalculationValues.HelperLaboutCostPerHr.rawValue * hours)
        }else{
            helpersCost = 0
        }
        print("Depreciation Cost: ", depreciation)
        print("Fuel Cost: ", fuelCost)
        print("Maintaince Cost: ", maintaince)
        print("Financing Cost: ", financing)
        print("Insurance Cost: ", insurance)
        print("Admin Cost: ", admin)
        print("Profession Services: ", profservices)
        print("Office Supplies: ", officeSupplies)
        print("Telecom: ", telecom)
        print("Bank Charges: ", bankCharges)
        print("Driver Labour Cost: ", driverLabour)
        print("Helper(s) Cost: ", helpersCost)
        
        //WITHOUT MARKUP
        let totalCost = depreciation + fuelCost + maintaince + financing + insurance + admin + profservices + officeSupplies + telecom + bankCharges + driverLabour + helpersCost
        
        completionHandler(totalCost)
    }
```
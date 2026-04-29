# Unit Constants

### Description

The **UnitConstants** enumeration is used with many of the methods of
the **UnitsOfMeasure** object for specifying a unit identification
number (**UnitID**) from the set of numbers which correspond to the set
of units aliases which is defined by the delivered system.

### Remarks

The methods on the **UnitsOfMeasure** object do not explicitly use the
**UnitConstants** data type when specifying unit identification numbers
because it is possible for users to add user-defined units into the
system via the Automation api. Such user-defined units cannot be known
to the enumeration and thus must be an intrinsic numeric data type.

**Constant Value Meaning**

  ------------------------------------------------------------------- ----------------------- ----------------------------------------
  ***igDistanceMeter***\                                              59\                     Meter\

  ***igDistanceNanometer***\                                          60\                     Nanometer\

  ***igDistanceMillimeter***\                                         61\                     Millimeter\

  ***igDistanceCentimeter***\                                         62\                     Centimeter\

  ***igDistanceKilometer***\                                          63\                     Kilometer\

  ***igDistanceInch***\                                               64\                     Inch\

  ***igDistanceFoot***\                                               65\                     Foot\

  ***igDistanceYard***\                                               66\                     Yard\

  ***igDistanceMile***\                                               67\                     Mile\

  ***igDistanceTenth***\                                              68\                     Tenth\

  ***igDistanceHundredth***\                                          69\                     Hundredth\

  ***igDistanceThousandth***\                                         70\                     Thousandth\

  ***igDistanceRod***\                                                71\                     Rod\

  ***igDistancePole***\                                               72\                     Pole\

  ***igDistanceLink***\                                               73\                     Link\

  ***igDistanceChain***\                                              74\                     Chain\

  ***igDistancePoint***\                                              75\                     Point\

  ***igDistanceFurlong***\                                            76\                     Furlong\

  ***igAngleRadian***\                                                77\                     Radian\

  ***igAngleDegree***\                                                78\                     Degree\

  ***igAngleMinute***\                                                79\                     Minute\

  ***igAngleSecond***\                                                80\                     Second\

  ***igAngleGradian***\                                               81\                     Gradian\

  ***igAngleRevolution***\                                            82\                     Revolution\

  ***igMassKilogram***\                                               83\                     Kilogram\

  ***igMassGram***\                                                   84\                     Gram\

  ***igMassMilligram***\                                              85\                     Milligram\

  ***igMassMegagram***\                                               86\                     Megagram\

  ***igMassGrain***\                                                  87\                     Grain\

  ***igMassSlug***\                                                   88\                     Slug\

  ***igMassPoundMass***\                                              89\                     PoundMass\

  ***igMassSlinch***\                                                 90\                     Slinch\

  ***igMassOunce***\                                                  91\                     Ounce\

  ***igMassMetricTon***\                                              92\                     MetricTon\

  ***igMassLongTon***\                                                93\                     LongTon\

  ***igMassShortTon***\                                               94\                     ShortTon\

  ***igTimeSecond***\                                                 95\                     Second\

  ***igTimeMinute***\                                                 96\                     Minute\

  ***igTimeHour***\                                                   97\                     Hour\

  ***igTimeDay***\                                                    98\                     Day\

  ***igTimeWeek***\                                                   99\                     Week\

  ***igTimeYear***\                                                   100\                    Year\

  ***igTimeMillisecond***\                                            101\                    Millisecond\

  ***igTimeNanosecond***\                                             102\                    Nanosecond\

  ***igTemperatureKelvin***\                                          103\                    Kelvin\

  ***igTemperatureFahrenheit***\                                      104\                    Fahrenheit\

  ***igTemperatureCelcius***\                                         105\                    Celcius\

  ***igTemperatureRankine***\                                         106\                    Rankine\

  ***igElectricChargeAmpere***\                                       107\                    Ampere\

  ***igLuminousIntensityCandela***\                                   108\                    Candela\

  ***igAmountOfSubstanceMole***\                                      109\                    Mole\

  ***igSolidAngleSteradian***\                                        110\                    Steradian\

  ***igAngularAccelerationRadianPerSqrSecond***\                      111\                    RadianPerSquareSecond\

  ***igAngularAccelerationDegreePerSqrSecond***\                      112\                    DegreePerSquareSecond\

  ***igAngularAccelerationCyclePerSqrSecond***\                       113\                    CyclePerSquareSecond\

  ***igAngularMomentumKilogramSqrMeterPerSecond***\                   114\                    KilogramSquareMeterPerSecond\

  ***igAngularVelocityRadianPerSecond***\                             115\                    RadianPerSecond\

  ***igAngularVelocityRadianPerMinute***\                             116\                    RadianPerMinute\

  ***igAngularVelocityRadianPerHour***\                               117\                    RadianPerHour\

  ***igAngularVelocityCyclePerSecond***\                              118\                    CyclePerSecond\

  ***igAngularVelocityCyclePerMinute***\                              119\                    CyclePerMinute\

  ***igAngularVelocityCyclePerHour***\                                120\                    CyclePerHour\

  ***igAngularVelocityDegreePerSecond***\                             121\                    DegreePerSecond\

  ***igAngularVelocityDegreePerMinute***\                             122\                    DegreePerMinute\

  ***igAngularVelocityDegreePerHour***\                               123\                    DegreePerHour\

  ***igAreaSquareMeter***\                                            124\                    SquareMeter\

  ***igAreaSquareMillimeter***\                                       125\                    SquareMillimeter\

  ***igAreaSquareCentimeter***\                                       126\                    SquareCentimeter\

  ***igAreaSquareKilometer***\                                        127\                    SquareKilometer\

  ***igAreaSquareInch***\                                             128\                    SquareInch\

  ***igAreaSquareFoot***\                                             129\                    SquareFoot\

  ***igAreaSquareYard***\                                             130\                    SquareYard\

  ***igAreaSquareMile***\                                             131\                    SquareMile\

  ***igAreaAcre***\                                                   132\                    Acre\

  ***igBodyForceNewtonPerCubicMeter***\                               133\                    NewtonPerCubicMeter\

  ***igBodyForceNewtonPerCubicCentimeter***\                          134\                    NewtonPerCubicCentimeter\

  ***igBodyForceNewtonPerCubicMillimeter***\                          135\                    NewtonPerCubicMillimeter\

  ***igBodyForceKilonewtonPerCubicMeter***\                           136\                    KilonewtonPerCubicMeter\

  ***igBodyForcePoundForcePerCubicInch***\                            137\                    PoundForcePerCubicInch\

  ***igBodyForcePoundForcePerCubicFoot***\                            138\                    PoundForcePerCubicFoot\

  ***igCoefficientOfThermalExpansionPerKelvin***\                     139\                    PerKelvin\

  ***igCoefficientOfThermalExpansionPerCelcius***\                    140\                    PerCelcius\

  ***igCoefficientOfThermalExpansionPerFahrenheit***\                 141\                    PerFahrenheit\

  ***igCoefficientOfThermalExpansionPerRankine***\                    142\                    PerRankine\

  ***igDensityKilogramPerCubicMeter***\                               143\                    KilogramPerCubicMeter\

  ***igDensityKilogramPerCubicMillimeter***\                          144\                    KilogramPerCubicMillimeter\

  ***igDensityKilogramPerCubicCentimeter***\                          145\                    KilogramPerCubicCentimeter\

  ***igDensityPoundMassPerCubicFoot***\                               146\                    PoundMassPerCubicFoot\

  ***igDensityPoundMassPerCubicInch***\                               147\                    PoundMassPerCubicInch\

  ***igDensitySlugPerCubicFoot***\                                    148\                    SlugPerCubicFoot\

  ***igDensitySlinchPerCubicInch***\                                  149\                    SlinchPerCubicInch\

  ***igElectricalCapacitanceFarad***\                                 150\                    Farad\

  ***igElectricalConductanceSiemens***\                               151\                    Siemens\

  ***igElectricalFieldStrengthVoltPerMeter***\                        152\                    VoltPerMeter\

  ***igElectricalPotentialVolt***\                                    153\                    Volt\

  ***igElectricalResistanceOhm***\                                    154\                    Ohm\

  ***igEnergyJoule***\                                                155\                    Joule\

  ***igEnergyMicrojoule***\                                           156\                    Microjoule\

  ***igEnergyKilojoule***\                                            157\                    Kilojoule\

  i***gEnergyWattSecond***\                                           158\                    WattSecond\

  ***igEnergyWattHour***\                                             159\                    WattHour\

  ***igEnergyKilowattHour***\                                         160\                    KilowattHour\

  ***igEnergyInchPoundForce***\                                       161\                    InchPoundForce\

  ***igEnergyFootPoundForce***\                                       162\                    FootPoundForce\

  ***igEnergyBtu***\                                                  163\                    BritishThermalUnit\

  ***igEnergyErg***\                                                  164\                    Erg\

  ***igEnergyElectronVolt***\                                         165\                    ElectronVolt\

  ***igEntropyJoulePerKelvin***\                                      166\                    JoulePerKelvin\

  ***igFilmCoefficientWattPerSqrMeterKelvin***\                       167\                    WattPerSqrMeterKelvin\

  ***igFilmCoefficientBtuPerHourSqrFootFahrenheit***\                 168\                    BtuPerHourSquareFootFahrenheit\

  ***igFilmCoefficientFootPoundPerSqrFootFahrenheit***\               169\                    FootPoundPerSquareFootFahrenheit\

  ***igFilmCoefficientInchPoundPerSqrInchFahrenheit***\               170\                    InchPoundPerSquareInchFahrenheit\

  ***igForceNewton***\                                                171\                    Newton\

  ***igForceNanonewton***\                                            172\                    Nanonewton\

  i***gForceMillinewton***\                                           173\                    Millinewton\

  ***igForceKilonewton***\                                            174\                    Kilonewton\

  ***igForcePoundForce***\                                            175\                    PoundForce\

  ***igForceDyne***\                                                  176\                    Dyne\

  ***igForceKip***\                                                   177\                    Kip\

  ***igForcePerAreaPascal***\                                         178\                    Pascal\

  ***igForcePerAreaMillipascal***\                                    179\                    Millipascal\

  ***igForcePerAreaKilopascal***\                                     180\                    Kilopascal\

  ***igForcePerAreaMegapascal***\                                     181\                    Megapascal\

  ***igForcePerAreaPoundForcePerSqrInch***\                           182\                    PoundForcePerSquareInch\

  ***igForcePerAreaKipPerSqrInch***\                                  183\                    KipPerSquareInch\

  ***igForcePerAreaPoundForcePerSqrFoot***\                           184\                    PoundForcePerSquareFoot\

  ***igForcePerAreaKipPerSqrFoot***\                                  185\                    KipPerSquareFoot\

  ***igForcePerAreaBar***\                                            186\                    Bar\

  ***igForcePerAreaMillibar***\                                       187\                    Millibar\

  ***igForcePerAreaAtmosphere***\                                     188\                    Atmosphere\

  ***igForcePerDistanceNewtonPerMeter***\                             189\                    NewtonPerMeter\

  ***igForcePerDistanceNewtonPerMillimeter***\                        190\                    NewtonPerMillimeter\

  ***igForcePerDistanceNewtonPerCentimeter***\                        191\                    NewtonPerCentimeter\

  ***igForcePerDistanceKilonewtonPerMeter***\                         192\                    KilonewtonPerMeter\

  ***igForcePerDistancePoundForcePerInch***\                          193\                    PoundForcePerInch\

  ***igForcePerDistancePoundForcePerFoot***\                          194\                    PoundForcePerFoot\

  ***igForcePerDistanceKipPerInch***\                                 195\                    KipPerInch\

  ***igForcePerDistanceKipPerFoot***\                                 196\                    KipPerFoot\

  ***igForcePerDistanceDynePerMeter***\                               197\                    DynePerMeter\

  ***igForcePerDistanceDynePerMillimeter***\                          198\                    DynePerMillimeter\

  ***igFrequencyPerSecond***\                                         199\                    PerSecond\

  ***igFrequencyPerMinute***\                                         200\                    PerMinute\

  ***igFrequencyPerHour***\                                           201\                    PerHour\

  ***igHeatCapacityJoulePerKilogramKelvin***\                         202\                    JoulePerKilogramKelvin\

  ***igHeatCapacityBtuPerPoundMassFahrenheit***\                      203\                    BtuPerPoundMassFahrenheit\

  ***igHeatFluxPerAreaWattPerSqrMeter***\                             204\                    WattPerSquareMeter\

  ***igHeatFluxPerAreaKilowattPerSqrMeter***\                         205\                    KilowattPerSquareMeter\

  ***igHeatFluxPerAreaInchPoundForcePerSecondSqrInch***\              206\                    InchPoundForcePerSecondSquareInch\

  ***igHeatFluxPerAreaFootPoundForcePerSecondSqrFoot***\              207\                    FootPoundForcePerSecondSquareFoot\

  ***igHeatFluxPerAreaBtuPerHourSqrFoot***\                           208\                    BtuPerHourSquareFoot\

  ***igHeatFluxPerAreaHorsepowerPerSqrFoot***\                        209\                    HorsepowerPerSquareFoot\

  ***igHeatFluxPerDistanceWattPerMeter***\                            210\                    WattPerMeter\

  ***igHeatFluxPerDistanceKilowattPerMeter***\                        211\                    KilowattPerMeter\

  ***igHeatFluxPerDistanceMicrowattPerMeter***\                       212\                    MicrowattPerMeter\

  ***igHeatFluxPerDistanceMicrowattPerMillimeter***\                  213\                    MicrowattPerMillimeter\

  ***igHeatFluxPerDistanceInchPoundForcePerSecondInch***\             214\                    InchPoundForcePerSecondInch\

  ***igHeatFluxPerDistanceBtuPerHourFoot***\                          215\                    BtuPerHourFoot\

  ***igHeatFluxPerDistanceHorsepowerPerFoot***\                       216\                    HorsepowerPerFoot\

  ***igHeatSourceWattPerCubicMeter***\                                217\                    WattPerCubicMeter\

  ***igHeatSourceKilowattPerCubicMeter***\                            218\                    KilowattPerCubicMeter\

  ***igHeatSourceInchPoundForcePerSecondCubicInch***\                 219\                    InchPoundForcePerSecondCubicInch\

  ***igHeatSourceFootPoundForcePerSecondCubicFoot***\                 220\                    FootPoundForcePerSecondCubicFoot\

  ***igHeatSourceBtuPerHourCubicFoot***\                              221\                    BtuPerHourCubicFoot\

  ***igHeatSourceHorsepowerPerCubicFoot***\                           222\                    HorsepowerPerCubicFoot\

  ***igIlluminanceLux***\                                             223\                    Lux\

  ***igLinearAccelerationMeterPerSqrSecond***\                        224\                    MeterPerSquareSecond\

  ***igLinearAccelerationKilometerPerSqrSecond***\                    225\                    KilometerPerSquareSecond\

  ***igLinearAccelerationMillimeterPerSqrSecond***\                   226\                    MillimeterPerSquareSecond\

  ***igLinearAccelerationCentimeterPerSqrSecond***\                   227\                    CentimeterPerSquareSecond\

  ***igLinearAccelerationInchPerSqrSecond***\                         228\                    InchPerSquareSecond\

  ***igLinearAccelerationFootPerSqrSecond***\                         229\                    FootPerSquareSecond\

  ***igLinearAccelerationMilePerSqrSecond***\                         230\                    MilePerSquareSecond\

  ***igLinearAccelerationMilePerSqrHour***\                           231\                    MilePerSquareHour\

  ***igLinearAccelerationKilometerPerSqrHour***\                      232\                    KilometerPerSquareHour\

  ***igLinearPerAngularMeterPerRadian***\                             233\                    MeterPerRadian\

  ***igLinearPerAngularMeterPerRevolution***\                         234\                    MeterPerRevolution\

  ***igLinearPerAngularMillimeterPerRevolution***\                    235\                    MillimeterPerRevolution\

  ***igLinearPerAngularInchPerRevolution***\                          236\                    InchPerRevolution\

  ***igLinearPerAngularFootPerRevolution***\                          237\                    FootPerRevolution\

  ***igLinearVelocityMeterPerSecond***\                               238\                    MeterPerSecond\

  ***igLinearVelocityMillimeterPerSecond***\                          239\                    MillimeterPerSecond\

  ***igLinearVelocityCentimeterPerSecond***\                          240\                    CentimeterPerSecond\

  ***igLinearVelocityKilometerPerSecond***\                           241\                    KilometerPerSecond\

  ***igLinearVelocityKilometerPerHour***\                             242\                    KilometerPerHour\

  ***igLinearVelocityInchPerSecond***\                                243\                    InchPerSecond\

  ***igLinearVelocityFootPerSecond***\                                244\                    FootPerSecond\

  ***igLinearVelocityMilePerSecond***\                                245\                    MilePerSecond\

  ***igLinearVelocityMilePerHour***\                                  246\                    MilePerHour\

  ***igLuminousFluxLumen***\                                          247\                    Lumen\

  ***igMagneticFieldStrengthAmperePerMeter***\                        248\                    AmperePerMeter\

  ***igMagneticFluxWeber***\                                          249\                    Weber\

  ***igMagneticFluxDensityTesla***\                                   250\                    Tesla\

  ***igMassFlowRateKilogramPerSecond***\                              251\                    KilogramPerSecond\

  ***igMassFlowRateGramPerSecond***\                                  252\                    GramPerSecond\

  ***igMassFlowRateMegagramPerSecond***\                              253\                    MegagramPerSecond\

  ***igMassFlowRatePoundMassPerSecond***\                             254\                    PoundMassPerSecond\

  ***igMassFlowRateSlugPerSecond***\                                  255\                    SlugPerSecond\

  ***igMassFlowRateSlinchPerSecond***\                                256\                    SlinchPerSecond\

  ***igMassMomentOfInertiaKilogramSqrMeter***\                        257\                    KilogramSquareMeter\

  ***igMassMomentOfInertiaKilogramSqrMillimeter***\                   258\                    KilogramSquareMillimeter\

  ***igMassMomentOfInertiaGramSqrMillimeter***\                       259\                    GramSquareMillimeter\

  ***igMassMomentOfInertiaGramSqrCentimeter***\                       260\                    GramSquareCentimeter\

  ***igMassMomentOfInertiaSlugSqrFoot***\                             261\                    SlugSquareFoot\

  ***igMassMomentOfInertiaSlugSqrInch***\                             262\                    SlugSquareInch\

  ***igMassMomentOfInertiaSlinchSqrInch***\                           263\                    SlinchSquareInch\

  ***igMassMomentOfInertiaPoundMassSqrInch***\                        264\                    PoundMassSquareInch\

  ***igMassMomentOfInertiaPoundMassSqrFoot***\                        265\                    PoundMassSquareFoot\

  ***igMassPerAreaKilogramPerSqrMeter***\                             266\                    KilogramPerSquareMeter\

  ***igMassPerAreaKilogramPerSqrMillimeter***\                        267\                    KilogramPerSquareMillimeter\

  ***igMassPerAreaGramPerSqrMillimeter***\                            268\                    GramPerSquareMillimeter\

  ***igMassPerAreaGramPerSqrCentimeter***\                            269\                    GramPerSquareCentimeter\

  ***igMassPerAreaSlugPerSqrInch***\                                  270\                    SlugPerSquareInch\

  ***igMassPerAreaSlugPerSqrFoot***\                                  271\                    SlugPerSquareFoot\

  ***igMassPerAreaSlinchPerSqrInch***\                                272\                    SlinchPerSquareInch\

  ***igMassPerAreaPoundMassPerSqrInch***\                             273\                    PoundMassPerSquareInch\

  ***igMassPerAreaPoundMassPerSqrFoot***\                             274\                    PoundMassPerSquareFoot\

  ***igMassPerLengthKilogramPerMeter***\                              275\                    KilogramPerMeter\

  ***igMassPerLengthKilogramPerMillimeter***\                         276\                    KilogramPerMillimeter\

  ***igMassPerLengthGramPerMillimeter***\                             277\                    GramPerMillimeter\

  ***igMassPerLengthGramPerCentimeter***\                             278\                    GramPerCentimeter\

  ***igMassPerLengthSlugPerInch***\                                   279\                    SlugPerInch\

  ***igMassPerLengthSlugPerFoot***\                                   280\                    SlugPerFoot\

  ***igMassPerLengthSlinchPerInch***\                                 281\                    SlinchPerInch\

  ***igMassPerLengthPoundMassPerInch***\                              282\                    PoundMassPerInch\

  ***igMassPerLengthPoundMassPerFoot***\                              283\                    PoundMassPerFoot\

  ***igMomentumKilogramMeterPerSecond***\                             284\                    KilogramMeterPerSecond\

  ***igPerDistancePerMeter***\                                        285\                    PerMeter\

  ***igPerDistancePerNanometer\***                                    ****286*\*              PerNanometer\

  ***igPerDistancePerMillimeter***\                                   287\                    PerMillimeter\

  ***igPerDistancePerCentimeter***\                                   288\                    PerCentimeter\

  ***igPerDistancePerKilometer***\                                    289\                    PerKilometer\

  ***igPerDistancePerInch***\                                         290\                    PerInch\

  ***igPerDistancePerFoot***\                                         291\                    PerFoot\

  ***igPerDistancePerYard***\                                         292\                    PerYard\

  ***igPerDistancePerMile***\                                         293\                    PerMile\

  ***igPerDistancePerTenth***\                                        294\                    PerTenth\

  ***igPerDistancePerHundredth***\                                    295\                    PerHundredth\

  ***igPerDistancePerMil***\                                          296\                    PerMil\

  ***igPowerWatt***\                                                  297\                    Watt\

  ***igPowerKilowatt***\                                              298\                    Kilowatt\

  ***igPowerMicrowatt***\                                             299\                    Microwatt\

  ***igPowerInchPoundForcePerSecond***\                               300\                    InchPoundForcePerSecond\

  ***igPowerFootPoundForcePerSecond***\                               301\                    FootPoundForcePerSecond\

  ***igPowerBtuPerHour***\                                            302\                    BtuPerHour\

  ***igPowerHorsepower***\                                            303\                    Horsepower\

  ***igQuantityOfElectricityCoulomb***\                               304\                    Coulomb\

  ***igRadiantIntensityWattPerSteradian***\                           305\                    WattPerSteradian\

  ***igRotationalStiffnessNewtonMeterPerRadian***\                    306\                    NewtonMeterPerRadian\

  ***igRotationalStiffnessNewtonMeterPerDegree***\                    307\                    NewtonMeterPerDegree\

  ***igRotationalStiffnessNewtonMillimeterPerRadian***\               308\                    NewtonMillimeterPerRadian\

  ***igRotationalStiffnessNewtonMillimeterPerDegree***\               309\                    NewtonMillimeterPerDegree\

  ***igRotationalStiffnessKilonewtonMeterPerRadian***\                310\                    KilonewtonMeterPerRadian\

  ***igRotationalStiffnessKilonewtonMeterPerDegree***\                311\                    KilonewtonMeterPerDegree\

  ***igRotationalStiffnessPoundForceInchPerRadian***\                 312\                    PoundForceInchPerRadian\

  ***igRotationalStiffnessPoundForceInchPerDegree***\                 313\                    PoundForceInchPerDegree\

  ***igRotationalStiffnessPoundForceFootPerRadian***\                 314\                    PoundForceFootPerRadian\

  ***igRotationalStiffnessPoundForceFootPerDegree***\                 315\                    PoundForceFootPerDegree\

  ***igSecondMomentOfAreaMeterToFourth***\                            316\                    MeterToFourth\

  ***igSecondMomentOfAreaMillimeterToFourth***\                       317\                    MillimeterToFourth\

  ***igSecondMomentOfAreaCentimeterToFourth***\                       318\                    CentimeterToFourth\

  ***igSecondMomentOfAreaInchToFourth***\                             319\                    InchToFourth\

  ***igSecondMomentOfAreaFootToFourth***\                             320\                    FootToFourth\

  ***igThermalConductivityWattPerMeterCelcius***\                     321\                    WattPerMeterCelcius\

  ***igThermalConductivityKilowattPerMeterCelcius***\                 322\                    KilowattPerMeterCelcius\

  ***igThermalConductivityBtuPerHourFahrenheit***\                    323\                    BtuPerHourFahrenheit\

  ***igThermalConductivityInchPoundForcePerSecondInchFahrenheit***\   324\                    InchPoundForcePerSecondInchFahrenheit\

  ***igDynamicViscosityPascalSecond***\                               325\                    PascalSecond\

  ***igDynamicViscosityKilopascalSecond***\                           326\                    KilopascalSecond\

  ***igDynamicViscosityMegapascalSecond***\                           327\                    MegapascalSecond\

  ***igDynamicViscosityPoundForceSecondPerSqrInch***\                 328\                    PoundForceSecondPerSquareInch\

  ***igKinematicViscositySqrMeterPerSecond***\                        329\                    SquareMeterPerSecond\

  ***igKinematicViscositySqrMillimeterPerSecond***\                   330\                    SquareMillimeterPerSecond\

  ***igKinematicViscositySqrCentimeterPerSecond***\                   331\                    SquareCentimeterPerSecond\

  ***igKinematicViscositySqrInchPerSecond***\                         332\                    SquareInchPerSecond\

  ***igKinematicViscositySqrFootPerSecond***\                         333\                    SquareFootPerSecond\

  ***igVolumeCubicMeter***\                                           334\                    CubicMeter\

  ***igVolumeCubicMillimeter***\                                      335\                    CubicMillimeter\

  ***igVolumeLiter***\                                                336\                    Liter\

  ***igVolumeMilliliter***\                                           337\                    Milliliter\

  ***igVolumeCubicInch***\                                            338\                    CubicInch\

  ***igVolumeCubicFoot***\                                            339\                    CubicFoot\

  ***igVolumeCubicYard***\                                            340\                    CubicYard\

  ***igVolumeGallon***\                                               341\                    Gallon\

  ***igVolumeQuart***\                                                342\                    Quart\

  ***igVolumePint***\                                                 343\                    Pint\

  ***igVolumeFluidOunce***\                                           344\                    FluidOunce\

  ***igScalarNull***\                                                 346\                    Null\

  ***igVolumeFlowRateCubicMeterPerSecond***\                          347\                    CubicMeterPerSecond\

  ***igVolumeFlowRateCubicMillimeterPerSecond***\                     348\                    CubicMillimeterPerSecond\

  ***igVolumeFlowRateLiterPerSecond***\                               349\                    LiterPerSecond\

  ***igVolumeFlowRateMilliliterPerSecond***\                          350\                    MilliliterPerSecond\

  ***igVolumeFlowRateCubicInchPerSecond***\                           351\                    CubicInchPerSecond\

  ***igVolumeFlowRateCubicFootPerSecond***\                           352\                    CubicFootPerSecond\

  ***igVolumeFlowRateCubicYardPerSecond***\                           353\                    CubicYardPerSecond\

  ***igVolumeFlowRateGallonPerSecond***\                              354\                    GallonPerSecond\

  ***igVolumeFlowRateGallonPerMinute***\                              355\                    GallonPerMinute\

  ***igElectricalInductanceHenry***\                                  356\                    Henry\

  ***igAngleDegreeSymbol***\                                          357\                    DegreeSymbol\

  ***igAngleMinuteSymbol***\                                          358\                    MinuteSymbol\

  ***igAngleSecondSymbol***\                                          359\                    SecondSymbol\

  ***igDistanceFootSymbol***\                                         360\                    FootSymbol\

  ***igDistanceInchSymbol***\                                         361\                    InchSymbol\

  ***igAreaHectare***\                                                362\                    Hectare\

  ***igForcePerAreaNewtonPerSqrMillimeter***\                         363\                    NewtonPerSquareMillimeter\

  ***igDynamicViscosityPoise***\                                      364\                    Poise\

  ***igDynamicViscosityCentipoise***\                                 365\                    Centipoise\

  ***igVolumeCubicCentimeter***\                                      366\                    CubicCentimeter\

  ***igAngleDegreesMinutesSeconds\***                                 ****65536\              Degrees:Minutes:Seconds\

  ***igAngleHPFormat\***                                              ****65537\              HP format (dd.mmss)\

  ***igDistanceSurveyInchTwoCharacters\***                            ****65538\              SI (SurveyInch)\

  ***igDistanceSurveyKilofootTwoCharacters\***                        ****65539\              SK (SurveyKilofoot)\

  ***igDistanceSurveyFootTwoCharacters\***                            ****65540\              SF (SurveyFoot)\

  ***igDistanceNauticalMile\***                                       ****65541\              NauticalMile\

  ***igDistanceKilofoot\***                                           ****65542\              Kilofoot\

  ***igDistanceSurveyInch\***                                         ****65543\              SurveyInch\

  ***igDistanceSurveyFoot\***                                         ****65544\              SurveyFoot\

  ***igDistanceSurveyKilofoot\***                                     ****65545\              SurveyKilofoot\

  ***igAreaDeciare\***                                                ****65546\              Deciare\

  ***igAreaAres\***                                                   ****65547\              Ares\

  ***igAreaCentare\***                                                ****65548\              Centare\

  ***igAreaSquareRod\***                                              ****65549\              SquareRod\

  ***igAreaPerch\***                                                  ****65550\              Perch\

  ***igAreaSquareChain\***                                            ****65551\              SquareChain\

  ***igAreaSquareLink\***                                             ****65552\              SquareLink\

  ***igAngleDegreeMinutes\***                                         ****65553\              Degrees:Minutes\
  ------------------------------------------------------------------- ----------------------- ----------------------------------------

## `ApplicableIfcClass`

```csharp
public class PSD_IFC5.ApplicableIfcClass

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `String` | type |  | 


## `EnumerationValue`

```csharp
public class PSD_IFC5.EnumerationValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | definition |  | 
| `String` | ifdGuid |  | 
| `List<Localization>` | localizations |  | 
| `String` | name |  | 


## `IfcDataType`

```csharp
public enum PSD_IFC5.IfcDataType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | IfcAmountOfSubstanceMeasure |  | 
| `1` | IfcContextDependentMeasure |  | 
| `2` | IfcCountMeasure |  | 
| `3` | IfcDescriptiveMeasure |  | 
| `4` | IfcAreaMeasure |  | 
| `5` | IfcComplexNumber |  | 
| `6` | IfcElectricCurrentMeasure |  | 
| `7` | IfcLengthMeasure |  | 
| `8` | IfcLuminousIntensityMeasure |  | 
| `9` | IfcMassMeasure |  | 
| `10` | IfcNonNegativeLengthMeasure |  | 
| `11` | IfcNormalisedRatioMeasure |  | 
| `12` | IfcNumericMeasure |  | 
| `13` | IfcParameterValue |  | 
| `14` | IfcPlaneAngleMeasure |  | 
| `15` | IfcPositiveLengthMeasure |  | 
| `16` | IfcPositivePlaneAngleMeasure |  | 
| `17` | IfcPositiveRatioMeasure |  | 
| `18` | IfcRatioMeasure |  | 
| `19` | IfcSolidAngleMeasure |  | 
| `20` | IfcThermodynamicTemperatureMeasure |  | 
| `21` | IfcTimeMeasure |  | 
| `22` | IfcVolumeMeasure |  | 
| `23` | IfcBoolean |  | 
| `24` | IfcDate |  | 
| `25` | IfcDateTime |  | 
| `26` | IfcDuration |  | 
| `27` | IfcIdentifier |  | 
| `28` | IfcInteger |  | 
| `29` | IfcLabel |  | 
| `30` | IfcLogical |  | 
| `31` | IfcReal |  | 
| `32` | IfcText |  | 
| `33` | IfcTime |  | 
| `34` | IfcTimeStamp |  | 
| `35` | IfcAbsorbedDoseMeasure |  | 
| `36` | IfcAccelerationMeasure |  | 
| `37` | IfcAngularVelocityMeasure |  | 
| `38` | IfcAreaDensityMeasure |  | 
| `39` | IfcCompoundPlaneAngleMeasure |  | 
| `40` | IfcCurvatureMeasure |  | 
| `41` | IfcDoseEquivalentMeasure |  | 
| `42` | IfcDynamicViscosityMeasure |  | 
| `43` | IfcElectricCapacitanceMeasure |  | 
| `44` | IfcElectricChargeMeasure |  | 
| `45` | IfcElectricConductanceMeasure |  | 
| `46` | IfcElectricResistanceMeasure |  | 
| `47` | IfcElectricVoltageMeasure |  | 
| `48` | IfcEnergyMeasure |  | 
| `49` | IfcForceMeasure |  | 
| `50` | IfcFrequencyMeasure |  | 
| `51` | IfcHeatFluxDensityMeasure |  | 
| `52` | IfcHeatingValueMeasure |  | 
| `53` | IfcIlluminanceMeasure |  | 
| `54` | IfcInductanceMeasure |  | 
| `55` | IfcIntegerCountRateMeasure |  | 
| `56` | IfcIonConcentrationMeasure |  | 
| `57` | IfcIsothermalMoistureCapacityMeasure |  | 
| `58` | IfcKinematicViscosityMeasure |  | 
| `59` | IfcLinearForceMeasure |  | 
| `60` | IfcLinearMomentMeasure |  | 
| `61` | IfcLinearStiffnessMeasure |  | 
| `62` | IfcLinearVelocityMeasure |  | 
| `63` | IfcLuminousFluxMeasure |  | 
| `64` | IfcLuminousIntensityDistributionMeasure |  | 
| `65` | IfcMagneticFluxDensityMeasure |  | 
| `66` | IfcMagneticFluxMeasure |  | 
| `67` | IfcMassDensityMeasure |  | 
| `68` | IfcMassFlowRateMeasure |  | 
| `69` | IfcMassPerLengthMeasure |  | 
| `70` | IfcModulusOfElasticityMeasure |  | 
| `71` | IfcModulusOfLinearSubgradeReactionMeasure |  | 
| `72` | IfcModulusOfRotationalSubgradeReactionMeasure |  | 
| `73` | IfcModulusOfSubgradeReactionMeasure |  | 
| `74` | IfcMoistureDiffusivityMeasure |  | 
| `75` | IfcMolecularWeightMeasure |  | 
| `76` | IfcMomentOfInertiaMeasure |  | 
| `77` | IfcMonetaryMeasure |  | 
| `78` | IfcPHMeasure |  | 
| `79` | IfcPlanarForceMeasure |  | 
| `80` | IfcPowerMeasure |  | 
| `81` | IfcPressureMeasure |  | 
| `82` | IfcRadioActivityMeasure |  | 
| `83` | IfcRotationalFrequencyMeasure |  | 
| `84` | IfcRotationalMassMeasure |  | 
| `85` | IfcRotationalStiffnessMeasure |  | 
| `86` | IfcSectionModulusMeasure |  | 
| `87` | IfcSectionalAreaIntegralMeasure |  | 
| `88` | IfcShearModulusMeasure |  | 
| `89` | IfcSoundPowerLevelMeasure |  | 
| `90` | IfcSoundPowerMeasure |  | 
| `91` | IfcSoundPressureLevelMeasure |  | 
| `92` | IfcSoundPressureMeasure |  | 
| `93` | IfcSpecificHeatCapacityMeasure |  | 
| `94` | IfcTemperatureGradientMeasure |  | 
| `95` | IfcTemperatureRateOfChangeMeasure |  | 
| `96` | IfcThermalAdmittanceMeasure |  | 
| `97` | IfcThermalConductivityMeasure |  | 
| `98` | IfcThermalExpansionCoefficientMeasure |  | 
| `99` | IfcThermalResistanceMeasure |  | 
| `100` | IfcThermalTransmittanceMeasure |  | 
| `101` | IfcTorqueMeasure |  | 
| `102` | IfcVaporPermeabilityMeasure |  | 
| `103` | IfcVolumetricFlowRateMeasure |  | 
| `104` | IfcWarpingConstantMeasure |  | 
| `105` | IfcWarpingMomentMeasure |  | 


## `IfcVersion`

```csharp
public class PSD_IFC5.IfcVersion

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | schema |  | 
| `String` | version |  | 


## `Localization`

```csharp
public class PSD_IFC5.Localization

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | definition |  | 
| `String` | description |  | 
| `String` | example |  | 
| `String` | language |  | 
| `String` | name |  | 


## `Property`

```csharp
public class PSD_IFC5.Property

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | definition |  | 
| `String` | dictionaryIdentifier |  | 
| `String` | ifdGuid |  | 
| `String` | legacyGuid |  | 
| `String` | legacyGuidAsIfcGlobalId |  | 
| `List<Localization>` | localizations |  | 
| `String` | name |  | 
| `PublicationStatus` | status |  | 
| `TypeComplexProperty` | typeComplexProperty |  | 
| `TypePropertyBoundedValue` | typePropertyBoundedValue |  | 
| `TypePropertyEnumeratedValue` | typePropertyEnumeratedValue |  | 
| `TypePropertyListValue` | typePropertyListValue |  | 
| `TypePropertyReferenceValue` | typePropertyReferenceValue |  | 
| `TypePropertySingleValue` | typePropertySingleValue |  | 
| `TypePropertyTableValue` | typePropertyTableValue |  | 


## `PropertySet`

```csharp
public class PSD_IFC5.PropertySet

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<ApplicableIfcClass>` | applicableIfcClasses |  | 
| `String` | definition |  | 
| `IfcVersion` | ifcVersion |  | 
| `String` | ifdGuid |  | 
| `String` | legacyGuid |  | 
| `List<Localization>` | localizations |  | 
| `String` | name |  | 
| `List<Property>` | properties |  | 


## `PublicationStatus`

```csharp
public class PSD_IFC5.PublicationStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTime` | dateOfActivation |  | 
| `DateTime` | dateOfCreation |  | 
| `DateTime` | dateOfDeactivation |  | 
| `DateTime` | dateOfLastChange |  | 
| `DateTime` | dateOfRevision |  | 
| `DateTime` | dateOfVersion |  | 
| `String` | languageOfCreator |  | 
| `Int32` | revisionNumber |  | 
| `String` | status |  | 
| `Int32` | versionNumber |  | 


## `ReferenceClass`

```csharp
public enum PSD_IFC5.ReferenceClass
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | IfcMaterialDefinition |  | 
| `1` | IfcPerson |  | 
| `2` | IfcOrganization |  | 
| `3` | IfcPersonAndOrganization |  | 
| `4` | IfcExternalReference |  | 
| `5` | IfcTimeSeries |  | 
| `6` | IfcAddress |  | 
| `7` | IfcAppliedValue |  | 


## `TableDefValues`

```csharp
public class PSD_IFC5.TableDefValues

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IfcDataType` | dataType |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypeComplexProperty`

```csharp
public class PSD_IFC5.TypeComplexProperty
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `List<Property>` | subProperties |  | 


## `TypeOfValue`

```csharp
public class PSD_IFC5.TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | typeName |  | 


## `TypePropertyBoundedValue`

```csharp
public class PSD_IFC5.TypePropertyBoundedValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IfcDataType` | dataType |  | 
| `String` | LowerBoundValue |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 
| `String` | UpperBoundValue |  | 


## `TypePropertyEnumeratedValue`

```csharp
public class PSD_IFC5.TypePropertyEnumeratedValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<EnumerationValue>` | enumerationValues |  | 
| `String` | listName |  | 


## `TypePropertyListValue`

```csharp
public class PSD_IFC5.TypePropertyListValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IfcDataType` | dataType |  | 
| `List<String>` | listValues |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypePropertyReferenceValue`

```csharp
public class PSD_IFC5.TypePropertyReferenceValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | guid |  | 
| `String` | libraryName |  | 
| `ReferenceClass` | refType |  | 
| `String` | sectionref |  | 
| `String` | url |  | 


## `TypePropertySingleValue`

```csharp
public class PSD_IFC5.TypePropertySingleValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IfcDataType` | dataType |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypePropertyTableValue`

```csharp
public class PSD_IFC5.TypePropertyTableValue
    : TypeOfValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TableDefValues` | DefinedValue |  | 
| `TableDefValues` | DefiningValue |  | 
| `String` | Expression |  | 



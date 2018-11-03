## `ApplicableIfcClass`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `String` | type |  | 


## `EnumerationValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | definition |  | 
| `String` | ifdGuid |  | 
| `List<`[`Localization`](PSD_IFC5#localization)`>` | localizations |  | 
| `String` | name |  | 

## `IfcVersion`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | schema |  | 
| `String` | version |  | 


## `Localization`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | language |  | 
| `String` | name |  | 
| `String` | definition |  | 
| `String` | description |  | 
| `String` | example |  | 


## `Property`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `String` | definition |  | 
| [`DictionaryReference`](PSD_IFC5#DictionaryReference) | dictionaryReference|  | 
| `List<`[`Localization`](PSD_IFC5#localization)`>` | localizations |  | 
| [`PublicationStatus`](PSD_IFC5#publicationStatus) | status |  | 
| [`TypeComplexProperty`](PSD_IFC5#typeComplexProperty) | typeComplexProperty |  | 
| [`TypePropertyBoundedValue`](PSD_IFC5#typePropertyBoundedValue) | typePropertyBoundedValue |  | 
| [`TypePropertyEnumeratedValue`](PSD_IFC5#typePropertyEnumeratedValue) | typePropertyEnumeratedValue |  | 
| [`TypePropertyListValue`](PSD_IFC5#typePropertyListValue) | typePropertyListValue |  | 
| [`TypePropertyReferenceValue`](PSD_IFC5#typePropertyReferenceValue) | typePropertyReferenceValue |  | 
| [`TypePropertySingleValue`](PSD_IFC5#typePropertySingleValue) | typePropertySingleValue |  | 
| [`TypePropertyTableValue`](PSD_IFC5#typePropertyTableValue) | typePropertyTableValue |  | 


## `PropertySet`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `String` | definition |  | 
| [`DictionaryReference`](PSD_IFC5#DictionaryReference) | dictionaryReference|  | 
| `List<`[`ApplicableIfcClass`](PSD_IFC5#applicableIfcClass)`>` | applicableIfcClasses |  | 
| [`IfcVersion`](PSD_IFC5#ifcVersion) | ifcVersion |  | 
| `String` | legacyGuid |  | 
| `List<`[`Localization`](PSD_IFC5#localization)`>` | localizations |  | 
| `List<`[`Property`](PSD_IFC5#property)`>` | properties|  | 


## `PublicationStatus`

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


## `TableDefValues`

| Type | Name | Summary | 
| --- | --- | --- | 
| [`IfcDataType`](PSD_IFC5#IfcDataType) | dataType |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypeComplexProperty`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | name |  | 
| `List<`[`Property`](PSD_IFC5#property)`>` | subProperties |  | 


## `TypeOfValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | typeName |  | 


## `TypePropertyBoundedValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| [`IfcDataType`](PSD_IFC5#IfcDataType) | dataType |  | 
| `String` | LowerBoundValue |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 
| `String` | UpperBoundValue |  | 


## `TypePropertyEnumeratedValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<`[`EnumerationValue`](PSD_IFC5#EnumerationValue)`>` | enumerationValues |  | 
| `String` | listName |  | 


## `TypePropertyListValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| [`IfcDataType`](PSD_IFC5#IfcDataType) | dataType |  | 
| `List<String>` | listValues |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypePropertyReferenceValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | guid |  | 
| `String` | libraryName |  | 
| [`ReferenceClass`](PSD_IFC5#ReferenceClass) | refType |  | 
| `String` | sectionref |  | 
| `String` | url |  | 


## `TypePropertySingleValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| [`IfcDataType`](PSD_IFC5#IfcDataType) | dataType |  | 
| `String` | measureType |  | 
| `String` | unitType |  | 


## `TypePropertyTableValue`

| Type | Name | Summary | 
| --- | --- | --- | 
| [`TableDefValues`](PSD_IFC5#TableDefValues) | DefinedValue |  | 
| [`TableDefValues`](PSD_IFC5#TableDefValues) | DefiningValue |  | 
| `String` | Expression |  | 


## `DictionaryReference`

| Type | Name | Summary | 
| ------- | --- | --- | 
|`string` |dictionaryIdentifier |  | 
|`string` |dictionaryNamespace |  | 
|`string` |dictionaryWebUri |  | 
|`string` |dictionaryApiUri |  | 
|`string` |ifdGuid |The Globally Unique Identifier (GUID). The ifdGuid is referencing the IFD GUID in bSDD. The GUID has be be in the short IFC format (e.g. "3gkkW0qRmHuO00025QrE$V"). | 
|`string` |legacyGuid | The Globally Unique Identifier (GUID) of the PSets files in the UUID-notation without dashes (e.g. "57735433d37a4372b84c44a53ac146fa"). The legacyGuid is not referencing the IFD GUID in bSDD in all cases. | 
|`string` |legacyGuidAsIfcGlobalId |The Globally Unique Identifier (GUID) of the PSets files in the short IFC notation  (e.g. "1NSrGpqtf3ShXCHAKwmKRw") . The legacyGuidAsIfcGlobalId is not referencing the IFD GUID in bSDD in all cases.   | 

## `ReferenceClass`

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

## `IfcDataType`

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | IfcAmountOfSubstanceMeasure | [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcamountofsubstancemeasure.htm) | 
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
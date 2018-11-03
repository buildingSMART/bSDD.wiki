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
| `0` | IfcAmountOfSubstanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcamountofsubstancemeasure.htm) | 
| `1` | IfcContextDependentMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifccontextdependentmeasure.htm) | 
| `2` | IfcCountMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifccountmeasure.htm) | 
| `3` | IfcDescriptiveMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcdescriptivemeasure.htm) | 
| `4` | IfcAreaMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcareameasure.htm) | 
| `5` | IfcComplexNumber| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifccomplexnumber.htm) | 
| `6` | IfcElectricCurrentMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectriccurrentmeasure.htm) | 
| `7` | IfcLengthMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclengthmeasure.htm) | 
| `8` | IfcLuminousIntensityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcluminousintensitymeasure.htm) | 
| `9` | IfcMassMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmassmeasure.htm) | 
| `10` | IfcNonNegativeLengthMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcnonnegativelengthmeasure.htm) | 
| `11` | IfcNormalisedRatioMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcnormalisedratiomeasure.htm) | 
| `12` | IfcNumericMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcnumericmeasure.htm) | 
| `13` | IfcParameterValue| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcparametervalue.htm) | 
| `14` | IfcPlaneAngleMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcplaneanglemeasure.htm) | 
| `15` | IfcPositiveLengthMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcpositivelengthmeasure.htm) | 
| `16` | IfcPositivePlaneAngleMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcpositiveplaneanglemeasure.htm) | 
| `17` | IfcPositiveRatioMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcpositiveratiomeasure.htm) | 
| `18` | IfcRatioMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcratiomeasure.htm) | 
| `19` | IfcSolidAngleMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsolidanglemeasure.htm) | 
| `20` | IfcThermodynamicTemperatureMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermodynamictemperaturemeasure.htm) | 
| `21` | IfcTimeMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctimemeasure.htm) | 
| `22` | IfcVolumeMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcvolumemeasure.htm) | 
| `23` | IfcBoolean| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcboolean.htm) | 
| `24` | IfcDate| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcdate.htm) | 
| `25` | IfcDateTime| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcdatetime.htm) | 
| `26` | IfcDuration| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcduration.htm) | 
| `27` | IfcIdentifier| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcidentifier.htm) | 
| `28` | IfcInteger| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcinteger.htm) | 
| `29` | IfcLabel| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclabel.htm) | 
| `30` | IfcLogical| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclogical.htm) | 
| `31` | IfcReal| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcreal.htm) | 
| `32` | IfcText| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctext.htm) | 
| `33` | IfcTime| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctime.htm) | 
| `34` | IfcTimeStamp| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctimestamp.htm) | 
| `35` | IfcAbsorbedDoseMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcabsorbeddosemeasure.htm) | 
| `36` | IfcAccelerationMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcaccelerationmeasure.htm) | 
| `37` | IfcAngularVelocityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcangularvelocitymeasure.htm) | 
| `38` | IfcAreaDensityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcareadensitymeasure.htm) | 
| `39` | IfcCompoundPlaneAngleMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifccompoundplaneanglemeasure.htm) | 
| `40` | IfcCurvatureMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifccurvaturemeasure.htm) | 
| `41` | IfcDoseEquivalentMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcdoseequivalentmeasure.htm) | 
| `42` | IfcDynamicViscosityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcdynamicviscositymeasure.htm) | 
| `43` | IfcElectricCapacitanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectriccapacitancemeasure.htm) | 
| `44` | IfcElectricChargeMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectricchargemeasure.htm) | 
| `45` | IfcElectricConductanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectricconductancemeasure.htm) | 
| `46` | IfcElectricResistanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectricresistancemeasure.htm) | 
| `47` | IfcElectricVoltageMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcelectricvoltagemeasure.htm) | 
| `48` | IfcEnergyMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcenergymeasure.htm) | 
| `49` | IfcForceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcforcemeasure.htm) | 
| `50` | IfcFrequencyMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcfrequencymeasure.htm) | 
| `51` | IfcHeatFluxDensityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcheatfluxdensitymeasure.htm) | 
| `52` | IfcHeatingValueMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcheatingvaluemeasure.htm) | 
| `53` | IfcIlluminanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcilluminancemeasure.htm) | 
| `54` | IfcInductanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcinductancemeasure.htm) | 
| `55` | IfcIntegerCountRateMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcintegercountratemeasure.htm) | 
| `56` | IfcIonConcentrationMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcionconcentrationmeasure.htm) | 
| `57` | IfcIsothermalMoistureCapacityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcisothermalmoisturecapacitymeasure.htm) | 
| `58` | IfcKinematicViscosityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifckinematicviscositymeasure.htm) | 
| `59` | IfcLinearForceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclinearforcemeasure.htm) | 
| `60` | IfcLinearMomentMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclinearmomentmeasure.htm) | 
| `61` | IfcLinearStiffnessMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclinearstiffnessmeasure.htm) | 
| `62` | IfcLinearVelocityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifclinearvelocitymeasure.htm) | 
| `63` | IfcLuminousFluxMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcluminousfluxmeasure.htm) | 
| `64` | IfcLuminousIntensityDistributionMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcluminousintensitydistributionmeasure.htm) | 
| `65` | IfcMagneticFluxDensityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmagneticfluxdensitymeasure.htm) | 
| `66` | IfcMagneticFluxMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmagneticfluxmeasure.htm) | 
| `67` | IfcMassDensityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmassdensitymeasure.htm) | 
| `68` | IfcMassFlowRateMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmassflowratemeasure.htm) | 
| `69` | IfcMassPerLengthMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmassperlengthmeasure.htm) | 
| `70` | IfcModulusOfElasticityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmodulusofelasticitymeasure.htm) | 
| `71` | IfcModulusOfLinearSubgradeReactionMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmodulusoflinearsubgradereactionmeasure.htm) | 
| `72` | IfcModulusOfRotationalSubgradeReactionMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmodulusofrotationalsubgradereactionmeasure.htm) | 
| `73` | IfcModulusOfSubgradeReactionMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmodulusofsubgradereactionmeasure.htm) | 
| `74` | IfcMoistureDiffusivityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmoisturediffusivitymeasure.htm) | 
| `75` | IfcMolecularWeightMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmolecularweightmeasure.htm) | 
| `76` | IfcMomentOfInertiaMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmomentofinertiameasure.htm) | 
| `77` | IfcMonetaryMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcmonetarymeasure.htm) | 
| `78` | IfcPHMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcphmeasure.htm) | 
| `79` | IfcPlanarForceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcplanarforcemeasure.htm) | 
| `80` | IfcPowerMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcpowermeasure.htm) | 
| `81` | IfcPressureMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcpressuremeasure.htm) | 
| `82` | IfcRadioActivityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcradioactivitymeasure.htm) | 
| `83` | IfcRotationalFrequencyMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcrotationalfrequencymeasure.htm) | 
| `84` | IfcRotationalMassMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcrotationalmassmeasure.htm) | 
| `85` | IfcRotationalStiffnessMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcrotationalstiffnessmeasure.htm) | 
| `86` | IfcSectionModulusMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsectionmodulusmeasure.htm) | 
| `87` | IfcSectionalAreaIntegralMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsectionalareaintegralmeasure.htm) | 
| `88` | IfcShearModulusMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcshearmodulusmeasure.htm) | 
| `89` | IfcSoundPowerLevelMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsoundpowerlevelmeasure.htm) | 
| `90` | IfcSoundPowerMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsoundpowermeasure.htm) | 
| `91` | IfcSoundPressureLevelMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsoundpressurelevelmeasure.htm) | 
| `92` | IfcSoundPressureMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcsoundpressuremeasure.htm) | 
| `93` | IfcSpecificHeatCapacityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcspecificheatcapacitymeasure.htm) | 
| `94` | IfcTemperatureGradientMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctemperaturegradientmeasure.htm) | 
| `95` | IfcTemperatureRateOfChangeMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctemperaturerateofchangemeasure.htm) | 
| `96` | IfcThermalAdmittanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermaladmittancemeasure.htm) | 
| `97` | IfcThermalConductivityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermalconductivitymeasure.htm) | 
| `98` | IfcThermalExpansionCoefficientMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermalexpansioncoefficientmeasure.htm) | 
| `99` | IfcThermalResistanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermalresistancemeasure.htm) | 
| `100` | IfcThermalTransmittanceMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcthermaltransmittancemeasure.htm) | 
| `101` | IfcTorqueMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifctorquemeasure.htm) | 
| `102` | IfcVaporPermeabilityMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcvaporpermeabilitymeasure.htm) | 
| `103` | IfcVolumetricFlowRateMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcvolumetricflowratemeasure.htm) | 
| `104` | IfcWarpingConstantMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcwarpingconstantmeasure.htm) | 
| `105` | IfcWarpingMomentMeasure| [see here](http://www.buildingsmart-tech.org/ifc/IFC4/Add2TC1/html/link/ifcwarpingmomentmeasure.htm) | 
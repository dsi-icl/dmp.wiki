# **Formatting a field file to be uploaded to ITMAT-Broker.**
### _This page will describes how to generate a field file that are accepted by ITMAT-Broker, e.g. the definition/description of your own fields. Only csv format is supported._

* Define your data fields <br/><br/>
 
    We support 11 attributed that can be used to define/describe a field. The names of these attributes must be listed in the first line of your file as the header. The supported attributes are:


    | Attribute Name | Descriptions | Optional | Examples | Notes |
    | -------------- | ------------ | -------- | -------- | ----- |
    | fieldId | Id of the field | No | 42| |
    | fieldName| Name of the field | No | weight| |
    | valueType | Datatype of the field| No | i | Detailed datatypes can be viewed in [https://github.com/dsi-icl/itmat-broker/wiki/Data-Standards](Datatypes) |
    | possibleValues | Possible values of the field | Yes | [50, 60] | This attribute cannot be empty if valueType equals to 'c' |
    | unit | Unit of the field | Yes | Kg | |
    | path | Path of the field | No | Demographics>Baselines| |
    | numOfTimePoints| Number of time points | No | 3 | |
    | numOfMeasurements | Number of measurements | No | 4 | |
    | startingTimePoint | Starting time point | No | 7 | |
    | startingMeasurement | Starting index of measurement | No | 3 | |
    | notes | Notes or additions | Yes | the weight of a subject| |

* Construct your own files.
    
    Settle down the names of the attributes above on the first line in your own csv format. Then for your own fields, fill in their details line by line. Remember not to misssing data that are compulsory. 


# Schema Changelog

This page supports ckan-ui [Changelog](https://github.com/bcgov/ckan-ui/blob/master/pages/changelog.md#change-log)

|**Audience**|**Description**|
|:---|:---|
| *BCDC Consumers* |Persons who use the published data in accordance to the dataset licence|
| *BCDC Data Providers* | Persons who prepare and publish data in the BC Data Catalogue|
| *BCDC Administrators* | Persons who assist with the publishing/retiring of data in the BC Data Catalogue|

## Table of Contents
+ [**Schema (Field, Label and Value) changes**](#schema-field-label-and-value-changes)
   - [**Schema changes**](#schema-changes)
   - [**Beta Record schema changes**](#beta-record-schema-changes)
   - [**Beta Resource schema changes**](#beta-resource-schema-changes)
      - [**Document/Tabular Data Resource level changes**](#document-and-tabular-data-resource-level-changes)
      - [**Geographic Data Resource level changes**](#geographic-data-resource-level-changes)
      - [**Webservice/API Resource level changes**](#webservice-and-API-resource-level-changes)
      - [**Application Resource level changes**](#application-resource-level-changes)
-----------------------

## Schema (Field, Label and Value) changes
+ **Field Labels** are what are visible in the user interface (UI).
   + No fields were removed from the databse, but some have been removed from the UI. 
+ **Field Names** are what are returned from the API.


## Release details and dates

### [2.1.1] 13-May-22 (Prod)

State `publish_state` moved under Published by for accessibility.

### [2.1] 18-Apr-22 (Prod)

**Added**
+ Projection `projection_name` ([#56](https://github.com/bcgov/ckanext-bcgov-schema/pull/56))
    + EPSG_3153 - NAD83(CSRS) BC Albers `epsg3153`
+ Resource data last refreshed `last_modified` added to UI ([#54](https://github.com/bcgov/ckanext-bcgov-schema/pull/54))
    +  Currently represents dates for BCGW and BCDC dataset sources 

**Changed**
+ Fields hidden now on only used for BC Geographic Warehouse datasets ([#56](https://github.com/bcgov/ckanext-bcgov-schema/pull/56))
    + Where Resource Storage Location `resource_storage_location` set to 'BC Geographic Warehouse  `bc geographic warehouse` 
        + Object Short Name `object_short_name`
        + Object Table Comments `object_table_comments`
        + Details `details`
+ Object Name `oject_name` now accessible to all resource types. Previously only Geographic ([#56](https://github.com/bcgov/ckanext-bcgov-schema/pull/56))|
+ Updated Help Text to be directed for editors - ? now no longer visible to viewers ([#54](https://github.com/bcgov/ckanext-bcgov-schema/pull/54)) 
+ Updated Labels ([#54](https://github.com/bcgov/ckanext-bcgov-schema/pull/54))
    + Frequency of Resource Update (was Resource Update Cycle) ([#58](https://github.com/bcgov/ckanext-bcgov-schema/pull/58))
    + Related Links (was More Info) ([#58](https://github.com/bcgov/ckanext-bcgov-schema/pull/58))
    + Title of Web Asset (was Description) ([#58](https://github.com/bcgov/ckanext-bcgov-schema/pull/58))
    + Data Collection Period (was Temporal Extent) ([#54](https://github.com/bcgov/ckanext-bcgov-schema/pull/54))
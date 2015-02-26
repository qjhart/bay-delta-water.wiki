# Landcover maps driven by external tie points

## Input data sets: 

* NASS Cropland Database Layer (CDL)
* National Land Cover Databaes (NLCD)
* Pesticide Use Reporting (PUR)
* NASS Yearly Inventory (NASS)
* California Augmented Multisource Landcover Map (CAML2010)
* Historical California Augmented Multisource Landcover Map (CAML-HIST)
* DWR Landuse Maps (DWR-LAND)
* California Parcel Maps (PARCELS)

### NASS Yearly Inventory (NASS)
The NASS inventory are aggregations of the USDA Farm service bureau.  NASS provides, at the county
level, total acres planted and harvested for the agricultural commodities in California.  

### Pesticide Use Reporting (PUR)
The PUR data is a publicly available dataset of pesticides that are applied on farms within California. This data is made available at the section (1mi^2) level. As with the NASS data, PUR data organized by commodities, and reports total acres for the application.

# Goal

The overall goal of the 

# Methodologies

The common method proposed for updates to existing landcover maps --explicitly including the CDL database-- will be to use external landcover tie points to drive the high resolution maps to match total acreage on as reported by these tiepoints. 

The two types of modifications fall broadly into two categories, GIS based, and image processing based.  The GIS based methods use intelligent decisions to modify existing high resolution maps without going back to the 

Modifications to existing high resolution landcover maps will also be used

## External Drivers

The two major drivers for determining the external forces used to map the spatial landuse distributions are PUR and NASS.  These two datasets both give independently reported estimates of landuse, both are available at a yearly basis, and both are existing production datasets.  However, both these landcover inputs are at a coarse scale.  Therefore, these data will be used as tie points for the high spatial resolution maps.  The more

## Remote sensing based modifications

The overall goal of the 

* 
* Verify that PUR and NASS Match

## GIS based crop modifications

* Expand/contract crops based on DWR fields 
* Expand/contract crops based on Parcels



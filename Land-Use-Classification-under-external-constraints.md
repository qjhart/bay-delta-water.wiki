The overall goal of this project is to develop high resolution land cover maps that make use of external constraints to drive the classification.  These external constraints are typically reported acreages of certain land use types that are reported for aggregated areas.  The idea is to make local modifications to the classification methodology so that these external constraints are met. 

For example, if it is reported that tomatoes take up a certain amount of acreage for a particular field, then the High resolution Cropland Data Layer (CDL) will be perturbed so that it's total tomato acreage matches that reported value.  

We will use the CDL as our base high resolution dataset, will investigating other potential bases, or a combination of them.  We anticipate that the two sources for external constraints will be the USDA Agricultural Statistics data, and California's Pesticide Use reports.

We will attempt to preform these perturbations using both GIS and image processing techniques.  The GIS processing will use external features including historical field delineations and ownership boundaries to 
identify regions that are likely to have homogeneous crop types.  These larger regions will be used to expand and contract the land cover datasets to match our external sources.

The image processing techniques will employ similar ideas, but will also include investigation of the spectral characteristics of the land use classification, to verify that only classes that are close to each other in the spectral will be converted in the task of matching external constraints.

Further combinations of these  techniques, and more sophisticated classification workflows will also be researched.

## Input data sets

The following is an incomplete list of datasets to use for this project.

* NASS Cropland Database Layer (CDL)
* National Land Cover Databaes (NLCD)
* Pesticide Use Reporting (PUR)
* NASS Yearly Inventory (NASS)
* California Augmented Multisource Landcover Map (CAML2010)
* Historical California Augmented Multisource Landcover Map (CAML-HIST)
* DWR Landuse Maps (DWR-LAND)
* California Parcel Maps (PARCELS)
* Landsat Imagery (L7 or L8)

# Methodologies

The common method proposed for updates to existing landcover maps --explicitly including the CDL database-- will be to use external landcover tie points to drive the high resolution maps to match total acreage on as reported by these tiepoints. 

The two types of modifications fall broadly into two categories, GIS based, and image processing based.  The GIS based methods use intelligent decisions to modify existing high resolution maps without going back to the original satellite imagery, 

## External Drivers

The two major drivers for determining the external forces used to map the spatial landuse distributions are PUR and NASS.  These two datasets both give independently reported estimates of landuse, both are available at a yearly basis, and both are existing production datasets.  However, both these landcover inputs are at a coarse scale.  Therefore, these data will be used as tie points for the high spatial resolution maps.

### NASS Yearly Inventory (NASS)
The NASS inventory are aggregations of the USDA Farm service bureau.  NASS provides, at the county
level, total acres planted and harvested for the agricultural commodities in California.  

### Pesticide Use Reporting (PUR)
The PUR data is a publicly available dataset of pesticides that are applied on farms within California. This data is made available at the section (1mi^2) level. As with the NASS data, PUR data organized by commodities, and reports total acres for the application.

## GIS Based Crop Modification

This method will attempt to reconcile differences between the CDL and the external data sources on a field by field method.  The first step will be to delineate individual fields using a combination of DWR crop mapping polygons with parcel boundaries.  These larger fields will the be assigned probabilities of belonging to certain land cover types.  This will be done by looking at the underlying CDL data layer with other potential landcover sources.  Then fields will be assigned to each land cover type based on their likelyhood of being in that class.

It is likely that this methodology will be an incomplete solution and will require transition of fields that are from other classes completely.  These transitions will look both at the external constraint acreages as well as some of the image processing results.

## Remote sensing based modifications

The remotely sensed modifications will use the underlying Landsat imagery information to more accurately guide the reconciliation of the external constraints with the base datasets. This processing will have a similar set of workflow as the GIS processing, with the added feature that land-cover classes that are similar will be assigned higher probabilities of being re-assigned.  Similar in this context, means pixels where the decision to assign them to one class or another was based on small differences in the metric used for that delineation.

It is unknown whether similarity will be based only on the CDL processing algorithm, or if additional classification metrics will be employed. 

# Deliverables 

The following products will be produced for this project.  These will be generated for the Delta Service Area.

* A summary of the external constraints, comparisons between their land use estimates, and discussion about potential sources of error.
* A pre-modification summary report on the differences between the CDL and external constraints
* A summary of the statistics of the CDL layer as compared to both DWR field delineations and parcel maps.  An understanding of how parcels may be divided into fields in this context.
* A GIS based processed reconciliation map of Land Cover types
* A post-modification summary report on the differences from this map and our external constraints
* A summary on the image processing methodologies used in the CDL, and how this classification is used to provide similarity metrics between land cover classes.
* Image processing based similarity index to help in land use swapping to match external constraints
* Image Processing / GIS processed reconciliation map of Land Cover Types
* A post-modification summary report on the differences from this map and our external constraints
* Final report including best practice for reconciliation, and additional proposed modifications
* Freely available source code repository using github to distribute maps and summaries, and to allow researchers access to the processing steps.

*Note* additional considerations may prompt for modifications to the deliverables as mutually agreed upon.


# Timeline 

# Budget 
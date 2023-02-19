# Architecture overview
Hestia is built up out of a set of independent services that communicate through subscribing to a (subset) of events in order to conduct actions.
In particular, main components are: 
* Hestia-Collect
* Hestia-Notify
* Hestia-Analyse

These services make use of a common library that defines model, utilities, and miscellaneous elements to standardize configuration and others in Hestia-Commons. 

## Service components
### Hestia-Collect
An extensible approach is taken to support Realtor advertisements from any kind of source. A prerequisite for this is that they need to do their postings in a structured and somewhat consistent manner. If this is not the case, the parsing of the advertisement will fail and manual action is required.

Collection of advertisements is scheduled on a regular basis, and can be configured in ==TODO==.
During collection, the following activities are conducted:
1. Scraping of the source page(s) corresponding to a realtor.
2. Conducting parsing of the properties from the scraped pages. This includes collecting URL, address, price, address, energy scores, zoning information, number of rooms and bathrooms, livable space, and more into the model. Data needs to be sanitized. This also includes 
3. Conduct a diff between the parsed properties and the properties that were previously registered.
4. Persist the newly parsed properties to the database.
5. Notify subscribed services and instances on the newly parsed properties.

Optimizations will be applied. For example, based on unique identifiers (e.g., URL, Address, ...) a property will not be parsed more than once a day. This increases performance and is intended to mitigate problems with API usage limitations (e.g., for geocoding), at the price of a limited delay of any changes that are made to that property by the realtor (e.g., price lowering).

### Hestia-Notify
.

### Hestia-Analyse
.

## Communications

# Requirements
As a general guideline for the project, we'd like to document some of the prominent functional and non-functional requirements for Hestia. In order to keep focus on the end-product, we will only do so in general terms for now, and leave a full analysis on requirements for a later time when maturity of the project imposes deeper understanding.
## Functional requirements
* Ability to pull property advertisements from multiple realtors 
* Agnostic to source from which property advertisements are collected
* Ability to filter property advertisements according to several parameters (e.g., number of rooms, price, ...)
* Ability to conduct deeper analysis on property advertisements to detect interesting outliers (e.g., price per m^2^, compared to average price in that region)
* Ability to perform push notifications when a new property conforming to certain parameters is detected  
## Non-functional requirements
* Scalable in terms of number of realtors and properties
* Flexible / Configurable
* Scalable in terms of performance - relatively quick notification (within bounds of possibility) is considered a plus
# Dependencies and Deployment
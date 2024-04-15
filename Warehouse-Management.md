


## Physical limit 
Most value-adding processes in an industrial plant involve the movement of the transformation of goods. In reality, not all changes in the physical world are feasible to be mirrored in a virtual system. Depending on the use case, an adequate level of detail and therefore complexity is to be determined that meets the requirements of the involved stakeholders regarding risk and customer satisfaction. 
Influental factors include the legal foundation, the 


# Atomic transactions within a WM system
* goods receipt
  Whenever an item enters the administrated roam, e.g. the delivery or production of new materials.
  A special case is the cancellation of a scrapping.
* goods issue
  Whenever an item leaves the administrated roam, e.g. the dispatch of goods to customers.
  A special case is scrapping.
* splits (commissioning)
  Creation of multiple, separately administrated units from a single unit.
* joins (commissioning)
  Creation of an unit of previously separately administrated units.
* relocation
  Movement of an administrated unit from one context to another, e.g. relocaton within a warehouse.
* inventory
  Synchronisation of the virtual system with the real system, e.g. the comparison of the quantities.

Building on this, the complex operations of the real world can be simulated.

Should a system only provide these atomic transactions or rather a subset of more complex transactions?


#Managed Items

The properties of all managed items in an WM system can be divided into
* properties demanding high integrity
  * quantities
  * locations
  * item identifiers
  * batch identifiers
  * material identifiers
  * durability (dates)
  * locks
* properties demanding high flexibility
  * additional item information, possibly changing, e.g. material information, hazardous substance labelling


# Synchonisation between multiple WM systems

A major concern in a . Often the distinction between an operational and aggregated perspective.
Results: unavoidable deviations between multiple WM systems. 

Ultimately those deviations need to be resolved.

##Multilevel inventory strategy 
inventory from the systems closest to the real system to
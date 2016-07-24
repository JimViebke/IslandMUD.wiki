This document is a work in progress.

​Metals gain and lose heat as a percentage of the difference between their temperature and the ambient temperature (rounded up to the nearest unit).

Heat
* Starting at MIN_WORKING_TEMPERATURE, a tool can be worked (that is, hammering will develop the form of the tool and reduce impurities). At and above MIN_CARBON_GAIN_TEMPERATURE, the tool absorbs units carbon, linearly over time and linearly with heat. Since this ignores the size of the item, under identical conditions an item that contains twice the iron will take twice the time to reach the same percentage of carbon. Forges cannot reach MIN_MELTING_TEMPERATURE.

Bloom
* When an item in a bloomery exceeds MIN_MELTING_TEMPERATURE, it loses form linearly, and transfers units of mass to a bloom. Items at or above MIN_MELTING_TEMPERATURE cannot be removed from the bloomery (unless the bloomery runs out of fuel and the now deformed item cools down).

Impurities
* Impurities are lost as a percentage (rounded up) per unit of time whenever the item is being working on and is above MIN_WORKING_TEMPERATURE. The temperature of the item above MIN_WORKING_TEMPERATURE affects the speed of this process.​
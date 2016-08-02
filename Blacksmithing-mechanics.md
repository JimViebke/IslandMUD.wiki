This document is a work in progress.

Metals gain and lose heat linearly towards the ambient temperature, rounded up to the nearest unit. The ambient temperature is either the air temperature or the temperature of a smelt or bloomery.

In ascending order: MIN_WORKING_TEMPERATURE < MIN_CARBON_GAIN_TEMPERATURE < MAX_FORGE_TEMPERATURE < MIN_MELTING_TEMPERATURE < MAX_SMELT_TEMPERATURE

Heat
* If a tool's temperature is greater than or equal to MIN_WORKING_TEMPERATURE, a tool can be worked (that is, hammering will linearly improve the tool's `form` and linearly reduce its `impurity` size).
* If a tool's temperature is greater than or equal to MIN_CARBON_GAIN_TEMPERATURE, a tool absorbs `carbon` units, linearly based on time and heat. Since this ignores the size of the item, under identical conditions an item that contains twice the total mass will take the same time to reach the same mass of carbon, and twice the time to reach the same percentage of carbon. Forges never reach MIN_MELTING_TEMPERATURE.

Bloom
* When an item in a bloomery exceeds MIN_MELTING_TEMPERATURE, it loses `form` linearly, and transfers units of mass to a bloom. Items at or above MIN_MELTING_TEMPERATURE cannot be removed from the bloomery (unless the bloomery runs out of fuel and the now deformed item cools down).

Impurities
* Impurities are lost as a percentage (rounded up) per unit of time whenever the item is being working on and is above MIN_WORKING_TEMPERATURE. The temperature of the item above MIN_WORKING_TEMPERATURE affects the speed of this process.​
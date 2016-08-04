This document is a work in progress. Any part may change in the future. This document is IslandMUD's spec for blacksmithing.

***

Metals gain and lose heat linearly towards the ambient temperature, rounded up to the nearest unit. Therefore, a hotter fire will not heat an item faster. The ambient temperature is either the air temperature or the temperature of a smelt or bloomery.

Temperature constants in ascending order: AIR_TEMPERATURE < MIN_WORKING_TEMPERATURE < MIN_CARBON_GAIN_TEMPERATURE < MAX_FORGE_TEMPERATURE < MIN_MELTING_TEMPERATURE < MAX_SMELT_TEMPERATURE

Heat
* If a tool's temperature is greater than or equal to MIN_WORKING_TEMPERATURE, a tool can be worked. When working a tool, it is removed from the heating container, and the user passively hammers it. The hammering process causes the tool to linearly approach 100% of `form` and linearly remove impurity units. The temperature of the tool linearly approaches AIR_TEMPERATURE, and when the tool's temperature reaches below MIN_WORKING_TEMPERATURE, hammering has no effect.
* If a tool's temperature is greater than or equal to MIN_CARBON_GAIN_TEMPERATURE, a tool gains `carbon` units, linearly based on time and heat. Since this ignores the size of the item, under identical conditions an item that contains twice the total mass of an otherwise identical item will take the same time to reach the same mass of carbon, and twice the time to reach the same percentage of carbon.

Bloom
* When an item in a bloomery exceeds MIN_MELTING_TEMPERATURE, it loses `form` linearly, and linearly transfers units of mass to a bloom. Items at or above MIN_MELTING_TEMPERATURE cannot be removed from a bloomery. Items below MIN_MELTING_TEMPERATURE can be removed from a bloomery, but will appear increasingly deformed based on how low their `form` is.

Impurities
* Impurities are lost linearly as the tool is worked on, which depends on the tool's temperature exceeding MIN_WORKING_TEMPERATURE. The temperature of the item above MIN_WORKING_TEMPERATURE does not affect the speed of this process.​
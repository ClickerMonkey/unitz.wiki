**Goals**:

- There should be a singular class which handles all operations.
- This class should be relatively immutable - each operation performed generates a new instance with the requested modifications.
- The class will have functions which produce a new instance (operations) and functions which produce a primitives (outputs)
- The class will have the following functions:
  - `Unitz( input: string|number|Unitz, separator: string ): Unitz`
    - Creates a new instance of Unitz
  - `scale( amount: number ): Unitz`
  - `scaleTo( unitValue: string ): Unitz`
    - If the Unitz class has 1gal you can say scaleTo 5gal and it will also multiply all other values as 
  - `combine( with: string|Unitz ): Unitz`
  - `subtract( amount: string|Unitz, allowNegatives: boolean ): Unitz`
  - `best(): Unitz`
    - Converts all numbers to the unit that best fits it
  - `filter( units: string|string[] ): Unitz'
  - `each( callback: function( value: number, unit: string ) ): Unitz`
  - `getScaleTo( unitValue: string ): number`
    - What would I need to scale this by to get to the given unit value?
  - `get( unit: string, options: UnitzOptions ): any`
  - `output( options: UnitzOptions ): any`
  - `convert( unit: string ): number`
    - With the units of the same class - convert to this unit and return the sum
  - `compound( options: UnitzOptions ): string`
    - Convert decimal unit values into fractions
  - `conversions( class: string, min: number, max: number, options: UnitzOptions ): any[]`
    - Generate conversions based on a class (1.5 pts is value, conversions would be 3 cups, 0.75 quarts, etc)

Output Options
- `withUnit: boolean`: If the output should have the unit appended to it
- `units: string[]`: List of valid units we want to output
- `delimiter: string`: The delimiter for separating different units
- `space: boolean`: If a space lies between the amount and the unit
- `long: boolean`: If the unit name should be used - or the abbreviation
- `fraction: boolean`: If fractions can be used in the output
- `denominators: number[]|{unit:number[]}`: The valid denominators (optionally per unit)
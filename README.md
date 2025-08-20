# Color

Color is a simple package for Nubo, that makes it easy to print colorized messages
to the console.

## Installation

With Nubo Packer, it's easier than you think.
Run the following command to install:

```bash
nubo add github.com/nubolang/color
```

## Usage

```nubo
import color from "pkg:nubolang/color"

println(color.Yellow("You did it!"))
```

Or just import what you need:

```
import { Red, Green: Ok } from "pkg:nubolang/color"

println(Red("Error: message"))
println(Ok("Success: OK"))
```

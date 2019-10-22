# Web-types

Welcome to `web-types`, the JSON standard to document web component libraries.

`Web-types` is a framework agnostic standard to provide IDEs and other tools with metadata information about contents of a web components library. It also provides extensions for a framework specific content.

# Supported features of web-types

|Feature|WebStorm (JetBrains IDEs)|
|---|:---:|
| **General**
| &nbsp;Description markup 
| &nbsp;&nbsp;&nbsp;• HTML |✅|
| &nbsp;&nbsp;&nbsp;• markdown |✅|
| &nbsp;&nbsp;&nbsp;• none |✅|
| &nbsp;Source navigation
| &nbsp;&nbsp;&nbsp;• file path with offset |✅|
| &nbsp;&nbsp;&nbsp;• module with symbol name |✅|
| &nbsp;Types syntax
| &nbsp;&nbsp;&nbsp;• TypeScript |❌|
| **Vue** 
| &nbsp;Component
| &nbsp;&nbsp;&nbsp;• code completion |✅|
| &nbsp;&nbsp;&nbsp;• documentation |✅|
| &nbsp;&nbsp;&nbsp;• input props |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ code completion |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ documentation |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ inspection if required |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ value
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▪︎ inspection if missing |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▪︎ kind
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▫︎ no value |❌| 
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▫︎ expression |✅| 
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▫︎ boolean/enum/string/number |❌| 
| &nbsp;&nbsp;&nbsp;• slots
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ code completion |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ documentation |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ parameters popup |❌|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ inspections |❌|
| &nbsp;&nbsp;&nbsp;• events
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ code completion |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ documentation |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ arguments |❌|
| &nbsp;&nbsp;&nbsp;• model |✅|
| &nbsp;Directive
| &nbsp;&nbsp;&nbsp;• code completion |✅|
| &nbsp;&nbsp;&nbsp;• documentation |✅|
| &nbsp;&nbsp;&nbsp;• value
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ inspection if required |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ inspection if disallowed |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ kind
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▪︎ no value |✅| 
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▪︎ expression |✅| 
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ▪︎ boolean/enum/string/number |❌| 
| &nbsp;&nbsp;&nbsp;• argument
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ code completion |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ patterns |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ documentation |✅**/❌|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ parameters popup |❌|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ inspection if required |❌|
| &nbsp;&nbsp;&nbsp;• modifiers
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ code completion |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ patterns |✅|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ documentation |✅**/❌|
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ◦ parameters popup |❌|
| &nbsp;Filter
| &nbsp;&nbsp;&nbsp;• code completion |✅|
| &nbsp;&nbsp;&nbsp;• documentation |✅*/❌|
| &nbsp;&nbsp;&nbsp;• signature |❌|

\* Not during code completion

\*\* Only during code completion
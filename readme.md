# FiveM Backdoor Scanner

Advanced backdoor and obfuscation scanner for FiveM resources.

Created by is4.

## Features

- Lua, JS and C# file scanning
- Detects suspicious natives and functions
- Basic obfuscation detection
- Detects common hidden backdoor patterns
- Recursive folder scan
- Console output with clean results

## Detected Patterns

Examples:

- loadstring
- eval(
- Function(
- TriggerServerEvent
- TriggerClientEvent
- PerformHttpRequestInternal
- SetHttpHandler
- fromCharCode
- _0x
- x64
- Obfuscated long strings

## Installation

Put the resource into your server resources folder.

Add this to server.cfg:

```cfg
ensure resource_name
```

## Usage

```bash
backdoorscan resources/[folder]
```

Example:

```bash
backdoorscan resources/[scripts]
```

## Notes

This scanner does not guarantee 100% detection.

Some resources use obfuscation for protection, others use it to hide malicious code. Humanity somehow managed to turn JavaScript into both a business model and a crime scene.

Always review suspicious files manually.

## Author

is4
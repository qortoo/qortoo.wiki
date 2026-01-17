# Limitations

This page outlines the constraints and validation rules for various identifiers in Qortoo.

## Collection Name

- Length: 1 – 47 characters
- Must start with an underscore (`_`) or a letter
- Allowed characters: letters, numbers, `.`, `_`, `~`, `-`
- Cannot start with `system.` or contain `.system.`

## Datatype Key

- Length: 1 – 255 characters
- Null character (`\0`) is not allowed
- Cannot start with `$`

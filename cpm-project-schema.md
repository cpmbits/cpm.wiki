```json
{
  "$id": "to_be_defined",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CPM Project",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "The project name."
    },
    "description": {
      "type": "string",
      "description": "Project description."
    },
    "packages": {
      "type": "array",
      "items": {
          "$ref": "#/definitions/Package"
      },
      "description": "The list of packages defined for the project.",
    },
    "plugins": {
      "type": "array",
      "items": {
          "$ref": "#/definitions/Plugin"
      },
      "description": "The list of packages defined for the project.",
    }
  },
  "definitions": {
    "Package": {
      "type": "string",
    },
    "Plugin": {
      "type": "object",
      "properties": {
        "name": {
          "type": "string",
          "example": "cest"
        },
        "version": {
          "type": "string",
          "example": "1.0",
        }
      }
    }
  }
}
```
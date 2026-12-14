# قرارداد نگاشت‌ها (Mapping Contract)

- Confluence: https://confluence.mohaymen.ir/pages/viewpage.action?pageId=315829784 (space STP, v10)
- Relevance: defines the persistence shape for micro-mappings (ریزنگاشت) inside the data model payload.

## Key points

- In each entity or relation binding, the optional field `position` holds its position in the mapping pattern; value is an object with `X` and `Y` numbers. This field can be dropped.

## JSON shape (jsonDefault of dataModel)

Top level: `dataModel` with `EntityElements[]`, `LinkElements[]`, `SemanticEntityElements[]`, `SemanticLinkElements[]`, plus `mappingDefinition`.

`mappingDefinition.elements[]`:

```json
{
  "elementKind": "entity" | "link",
  "elementGuid": "<guid of entity/relation type>",
  "bindings": [
    {
      "bindingGuid": "<uuid>",
      "name": "Buyer",
      "position": { "X": 1.5, "Y": 2.5 },
      "bindingOptions": { "createWithoutAttributes": false },
      "sourceDetails": {
        "sourceKind": "bdmp",
        "connectionId": "<uuid>",
        "warehouseId": 88
      },
      "conditions": [
        { "conditionKind": "regex", "columnId": 7, "regex": "^employee$" }
      ],
      "attributes": [
        { "attributeGuid": "<guid>", "columnId": 7, "isKey": true },
        { "attributeGuid": "<guid>", "columnId": 8, "isKey": true },
        { "attributeGuid": "<guid>", "columnId": 9, "isKey": false }
      ]
    }
  ]
}
```

Link (relation) bindings additionally have:

```json
"firstNode":  { "linkNodeKind": "bindingDerived", "bindingGuid": "<entity binding guid>" },
"secondNode": { "linkNodeKind": "bindingDerived", "bindingGuid": "<entity binding guid>" },
"attributes": [ { "attributeGuid": "<guid>", "columnId": 15 } ]
```

Notes:
- One entity element can have MANY bindings (= ریزنگاشت‌ها, e.g. "Buyer", "Seller") — each with its own sourceDetails + conditions + attribute→column mappings.
- `isKey` is per attribute inside a binding (multi-key supported in the sample).
- Relation bindings derive their two endpoints from entity bindings (`bindingDerived`), not from raw entity guids.
- `sourceKind` abstraction allows multiple source families later ("bdmp" first).

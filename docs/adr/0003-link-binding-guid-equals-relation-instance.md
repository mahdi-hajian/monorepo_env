# Link-binding guid equals the relation instance guid

Tab 4 stores one mapping record per **relation instance**. The mapping contract has no instance field on a link binding, and tab 3 micro-mappings use a fresh uuid `bindingGuid`. For link bindings only, `bindingGuid` is the relation instance guid so the tab-4 grid, upsert, and delete can find the record without extending the contract.

**Considered options**: generate a uuid like tab 3 (rejected — then the instance id must be stored somewhere the contract does not have); add a contract field (rejected — persistence wiring is out of this story); **chosen: `bindingGuid` = relation instance guid**.

Consequences: one mapping record per instance; saving the same instance overwrites that record; deleting a mapping never deletes the relation instance.

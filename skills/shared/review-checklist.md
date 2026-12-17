# ACE Skill Review Checklist

## Purpose
Use this checklist before returning generated ACE artifacts.

## When to use
Use this checklist after generating or updating ACE artifacts and before finalizing a response.

## Checklist

### Artifact correctness
- The correct artifact type was created.
- The generated files were placed in the correct project type.
- Every metadata object and resource reference required by the ACE artifact model is present, initialized, and points to an available resource. Use a similar working artifact as the reference for required metadata; missing or invalid references can prevent Toolkit saves, including triggering `Save All` `NullPointerException` failures.
- Any referenced graphical metadata resources, such as `colorGraphic16` or `colorGraphic32` assets, resolve to available resources.

### Project metadata — Application projects
When a new Application project is created, **all four of the following files must be present in the output** — not described in prose, actually created:
- `.project` — contains **exactly 2 natures**: `com.ibm.etools.msgbroker.tooling.applicationNature` and `com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature`. Do not add extra natures.
- `.settings/org.eclipse.core.resources.prefs` — **must be created as a file and contain the following exact content verbatim:**
```properties
eclipse.preferences.version=1
encoding/<project>=UTF-8
```
- `application.descriptor` in the project root.
- The `.msgflow` file(s) requested by the user.

### Project metadata — REST API projects
When a new REST API project is created, verify that:
- `openapi.json` (or the requested `swagger.json`) defines the API operations and their unique `operationId` values.
- `restapi.descriptor` contains a matching operation entry for every `operationId`, with the corresponding `<operationId>.subflow` implementation.
- A subflow exists for every operation, and any subflow containing a Compute node has a corresponding `.esql` file with a matching module name.
- The project includes the required `.project`, `.settings/org.eclipse.core.resources.prefs`, `restapi.descriptor`, and `gen/PROJECT_NAME.msgflow` files, with `PROJECT_NAME` replaced by the actual project folder name.

### Project metadata — Policy projects
- Any new Policy project contains the required metadata files.

### MQ operational policies
- If an MQ node references an operational policy, the matching resource name and policy type exist in an ACE Policy project, and the node reference matches them.
- The policy is included in the BAR deployment or deployed to the same Integration Server before the flow that uses it.
- If required connection parameters are unknown, report the missing values instead of inventing configuration.

### ISO8583 resources
- For ISO8583 or ISO message work, the ACE project root contains these schemas, copied in order from [`skills/shared/iso8583-resources`](iso8583-resources):
  1. `ISO8583Format.xsd`
  2. `ISO8583Types.xsd`
  3. `ISO8583_1987_Unpacked.xsd`
- `ISO8583Format.xsd` and `ISO8583Types.xsd` are unchanged from their FlowPilot references.
- The project copy of `ISO8583_1987_Unpacked.xsd` differs from its FlowPilot reference only in the two `schemaLocation` values, which point to sibling files `ISO8583Format.xsd` and `ISO8583Types.xsd`.

### Message flow nodes
- Every message flow node uses a validated `xmi:type`.
- HTTP Input and HTTP Reply nodes use `ComIbmWSInput.msgnode` and `ComIbmWSReply.msgnode` — **not** `ComIbmHTTPInput` or `ComIbmHTTPReply`.
- If any Compute node reads `InputRoot.XMLNSC.*`, confirm the upstream Input node has `messageDomainProperty` of `XMLNSC`. If it reads `InputRoot.JSON.Data`, confirm `messageDomainProperty` of `JSON`. A missing or mismatched messageDomainProperty causes silent empty-tree failures at runtime.

### Connector-specific
- Connector-specific rules were applied where relevant.
- Required schema files were created where relevant.
- Required policy files were created where relevant.

### ESQL correctness
- No direct cross-domain tree assignment (`SET OutputRoot.JSON.Data = InputRoot.XMLNSC.*`) — this produces duplicate keys for repeated elements.
- For transformations that build JSON from repeated input, build a repeatability table for the input elements that are mapped to JSON; map every repeating element to a `JSON.Array`, not a scalar.
- In those transformations, iterate repeating elements with `DECLARE ... REFERENCE TO [1]` + `WHILE LASTMOVE` + `MOVE ... NEXTSIBLING NAME`, with a `NAMESPACE` clause when the element is namespace-qualified. An existing `FOR ... AS ...[] DO` loop is valid and is not a defect.
- In those transformations, declare every JSON array with `CREATE FIELD ... IDENTITY (JSON.Array)` before populating it.
- In those transformations, create every JSON array object with `CREATE LASTCHILD ... TYPE Name` before assigning its fields.
- Every scalar leaf read from any message domain tree (including XMLNSC, JSON, and MRM) uses `FIELDVALUE()`.
- Output domain is initialised with `CREATE LASTCHILD OF OutputRoot DOMAIN 'JSON'` + `CREATE FIELD OutputRoot.JSON.Data` — not `SET OutputRoot.JSON.Data = NULL`.
- `CREATE OUTPUTROOT DOMAIN(...)` does not appear anywhere — it is not valid ACE ESQL syntax.
- There is no such built-in ESQL function named `RANDOM` although there is a built-in function named `RAND`

### Simplicity
- The flow topology is the minimum required to satisfy the request. Do not add Compute nodes, ESQL files, or transformation logic unless the user explicitly asked for transformation. A direct wire from Input to Reply is correct for a pass-through or echo pattern.

### Final response
- Version-specific assumptions were either confirmed or clearly stated.
- The final response includes a concise summary of what was created.
- If a new Application or REST API project was created, include the ACE Toolkit import guidance.

## Related files
- [`skills/shared/ace-projects.md`](ace-projects.md)
- [`skills/shared/policy-projects.md`](policy-projects.md)
- [`skills/shared/message-flow-rules.md`](message-flow-rules.md)

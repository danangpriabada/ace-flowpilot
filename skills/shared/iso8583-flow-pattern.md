# ISO8583 Request and Response Flow Pattern

Use this pattern for ACE flows that receive a JSON request, send an ISO8583 message to a core system, and return a JSON response.

## Outbound request

Build the outbound request in two Compute steps:

1. **JSON to XMLNSC.** Read scalar request values from `InputRoot.JSON.Data` with `FIELDVALUE()` and map them into `OutputRoot.XMLNSC.isomsg`. Set the MTI and populate the ISO fields required by the agreed message specification. Preserve `InputLocalEnvironment.Destination.HTTP.RequestIdentifier` when the HTTP response must be correlated with the request.
2. **XMLNSC to DFDL/ISO.** Follow the provided [`XMLNSC_TO_ISO.esql`](iso8583-examples/XMLNSC_TO_ISO.esql) Compute as the reference implementation. It copies message properties and local environment, sets the DFDL message type to `{}:isomsg`, creates the DFDL tree from the XMLNSC message, populates primary and optional secondary bitmaps from the available fields, serializes the DFDL message to a BLOB with `RootBitStream`, and applies the four-character length framing shown in `GenerateISOLength`.

Send the serialized BLOB to the core through the transport specified by the flow. The intermediate `XMLNSC.isomsg` is a mapping structure; the serialized DFDL BLOB is the ISO payload sent on the wire.

## Inbound response

Parse the core's ISO response using the DFDL schema so the message is available as `InputRoot.DFDL.isomsg`. In a Compute node, create the JSON response and map the agreed ISO fields to response properties. For example:

```esql
SET OutputRoot.JSON.Data.serviceName = 'inquiryBiller';
SET OutputRoot.JSON.Data.customerNumber = FIELDVALUE(InputRoot.DFDL.isomsg.Field062);
SET OutputRoot.JSON.Data.transactionId = FIELDVALUE(InputRoot.DFDL.isomsg.Field048);
SET OutputRoot.JSON.Data.responseCode = FIELDVALUE(InputRoot.DFDL.isomsg.Field039);
SET OutputRoot.JSON.Data.responseMessage = 'Success';
```

Use the actual field mapping, MTI, field widths, padding, and length-prefix format required by the interface specification. The provided XMLNSC-to-ISO reference uses a four-character length prefix and default `9999` marker; follow that framing when the user requests this implementation, and confirm a different core contract before changing it. Treat sample values and mappings as examples unless the user confirms them as the contract. Preserve the HTTP request identifier where the reply flow needs it.

## Project and ESQL requirements

- Place `ISO8583Format.xsd`, `ISO8583Types.xsd`, and `ISO8583_1987_Unpacked.xsd` in the ACE project root in the order and with the import-path adjustment described in [`ace-projects.md`](ace-projects.md#iso8583-resources).
- Use the DFDL message type expected by the project's schema, such as `{}:isomsg`, when serializing or parsing the message.
- Use `FIELDVALUE()` to read scalar leaf values from JSON, XMLNSC, and DFDL trees.
- Build bitmaps from the fields actually present in the outbound message, and set the secondary-bitmap indicator when a secondary bitmap is included.
- Keep transport framing separate from DFDL serialization. Apply or remove a length prefix only according to the core interface contract.
- Follow [`esql-guidelines.md`](esql-guidelines.md) and [`review-checklist.md`](review-checklist.md) for ESQL correctness and final review.

# ISO8583 Reference Resources

This folder contains the reference schemas for ISO8583 project work. Copy the three `.xsd` files unchanged into the ACE project root in this order:

1. `ISO8583Format.xsd`
2. `ISO8583Types.xsd`
3. `ISO8583_1987_Unpacked.xsd`

These files are the source of truth for this skill. Keep `ISO8583Format.xsd` and `ISO8583Types.xsd` unchanged when copying them. In the project copy of `ISO8583_1987_Unpacked.xsd`, change only the two `schemaLocation` values to the sibling filenames `ISO8583Format.xsd` and `ISO8583Types.xsd`; leave the checked-in reference unchanged. See [`../ace-projects.md`](../ace-projects.md#iso8583-resources) for the project setup guidance.

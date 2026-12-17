# ACE Toolkit Projects: Application and REST API Projects

## Purpose
This document defines the required structure for IBM App Connect Enterprise (ACE) Toolkit Application and REST API projects. ACE Toolkit also supports Integration Service projects, which are outside the scope of this guide.

## ISO8583 Resources

When a request mentions ISO8583 or asks to create or modify an ISO message, ensure the ACE project root contains these three schemas. Copy them from the checked-in references under [`skills/shared/iso8583-resources`](iso8583-resources), in this order:
1. `ISO8583Format.xsd`
2. `ISO8583Types.xsd`
3. `ISO8583_1987_Unpacked.xsd`

The first two project files, `ISO8583Format.xsd` and `ISO8583Types.xsd`, must remain byte-for-byte identical to their FlowPilot references. The project copy of `ISO8583_1987_Unpacked.xsd` must also match its FlowPilot reference except for the two `schemaLocation` values, which must point to the neighboring root files `ISO8583Format.xsd` and `ISO8583Types.xsd`. Keep all checked-in reference files unchanged.

For the request/response mapping between JSON, `XMLNSC.isomsg`, DFDL, and the core system, follow [`skills/shared/iso8583-flow-pattern.md`](iso8583-flow-pattern.md).

## XML project-name placeholders

In XML examples, use the literal text `PROJECT_NAME` as the project-name placeholder. Replace it once with the exact project folder name. For example, `<name>PROJECT_NAME</name>` becomes `<name>HelloNameAPI</name>`. Do not put the project name inside angle brackets or treat it as an XML element. After substitution, output the final XML without repeating the placeholder explanation.

## When to Create an Application Project
- If the user asks for a message flow, ESQL file, map, or related ACE Toolkit artifact and does not specify an existing Application project, create a new Application project.
- If the user does not provide a project name, use the message flow name without the `.msgflow` extension.

## Required Files in Application Projects
An ACE Toolkit Application project must contain:
- a `.project` file in the project root
- a `.settings` directory
- a `.settings/org.eclipse.core.resources.prefs` file
- an `application.descriptor` file in the project root

**Every one of these files must be created as explicit file output.** Do not describe the project structure in prose and omit any of them. If a file is listed here and not present in the output, the project is incomplete.

## `.project` File Requirements for an Application project
- Below is an example `.project` file
- Replace `PROJECT_NAME` with the actual project folder name.
- If the Application project needs to reference a shared library  (for example named `ExampleSharedLibrary`) then you must add content within the `<projects>` element like this: `<project>ExampleSharedLibrary</project>`
- Do not add, remove, or modify any `<nature>` entries — the file must contain exactly the two natures shown and no others.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
	<name>PROJECT_NAME</name>
	<comment></comment>
	<projects>
	</projects>
	<buildSpec>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibresourcevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.policy.ui.PolicyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.mbprojectbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mlibdfdlbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.adapters.adapterbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.sca.scabuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mbprojectresourcesbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.esql.lang.esqllangbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.map.builder.mslmappingbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowxsltbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.decision.service.ui.decisionservicerulebuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.pattern.capture.PatternBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.json.builder.JSONBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.restapi.ui.restApiDefinitionsBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.policy.ui.policybuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.msg.assembly.messageAssemblyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.dfdlqnamevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.bar.ext.barbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.unittest.ui.TestCaseBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
	</buildSpec>
	<natures>
		<nature>com.ibm.etools.msgbroker.tooling.applicationNature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature</nature>
	</natures>
</projectDescription>
```

## `.settings` Requirements for an Application project
**The `.settings/org.eclipse.core.resources.prefs` file must contain the following exact content verbatim:**

```properties
eclipse.preferences.version=1
encoding/<project>=UTF-8
```

## `application.descriptor` Requirements for an Application project
- The `application.descriptor` file must exist in the project root
- Below is an example `application.descriptor` file
- If the Application project needs to reference a shared library (for example named ExampleSharedLibrary) then you must add content within the `<references>` element like this: `<sharedLibraryReference><libraryName>ExampleSharedLibrary</libraryName></sharedLibraryReference>`
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns2:appDescriptor xmlns="http://com.ibm.etools.mft.descriptor.base" xmlns:ns2="http://com.ibm.etools.mft.descriptor.app">
<references/>
</ns2:appDescriptor>
```

## When to Create a REST API Project
- If the user asks for ACE to expose a REST API interface, or if the user provides a Swagger document or Open API document when describing the input data structure for a message flow, then create a new REST API project.
- In ACE, a REST API is a specialized application that can be called by HTTP clients. 
- The REST API project is structured to contain specific files that follow a particular pattern.
- Each REST API project must contain either an OpenAPI 3.0 document (named openapi.json) OR a Swagger 2.0 document (named swagger.json)
- If the user does not express a preference you should use an OpenAPI 3.0 document named openapi.json in preference to a Swagger 2.0 document.
- If using an OpenAPI 3.0 document and you are not told otherwise then by default within the info object, the title and description should match the name of the REST API project.
- If using an OpenAPI 3.0 document and you are not told otherwise then by default within the info object, the version should be set to 1.0.0
- If you create the OpenAPI 3.0 document yourself then the url property inside the servers array (inside openapi.json) should be based on a lower case version of the REST API project name and its version. For example, MyRESTAPI at version 1.0.0 would have a url of "/myrestapi/v1".
- If the user has supplied their own OpenAPI 3.0 document, keep its servers url as supplied. The path of that url is the published base path of the API, and clients already call it; rewriting it silently changes the API contract. Only check it against the ACE restrictions below (the same base URL in every server object, no server templating, a base path that is unique on the integration server), and ask the user before changing it if it breaks one of them.
- ACE places some restrictions on the Open API 3.0 documents that can be used to create a REST API that are documented here: https://www.ibm.com/docs/en/app-connect/13.0.x?topic=apis-restrictions-openapi-30-documents
- If using a Swagger 2.0 document and you are not told otherwise then by default the title and description should match the name of the REST API project.
- If using a Swagger 2.0 document and you are not told otherwise then by default the version should be set to 1.0.0
- If using a Swagger 2.0 document and you are not told otherwise then by default the basePath should be based on a lower case version of the REST API project name and its version. For example, MyRESTAPI at version 1.0.0 would have a basePath of "/myrestapi/v1"
- ACE places some restrictions on the Swagger documents that can be used to create a REST API that are documented here: https://www.ibm.com/docs/en/app-connect/13.0.x?topic=apis-restrictions-swagger-documents
- There is an example REST API Project available at [`skills/shared/ExampleAPI`](ExampleAPI)

## Required Files in REST API Projects
An ACE Toolkit REST API project must contain:
- a `.project` file in the project root
- a `.settings` directory
- a `.settings/org.eclipse.core.resources.prefs` file
- a `restapi.descriptor` file in the project root
- an `openapi.json` file in the project root (or alternatively if requested a `swagger.json` )
- a `gen/PROJECT_NAME.msgflow` file where `PROJECT_NAME` is the name of the REST API project
- an `OPERATION_ID.subflow` file for each operation defined in the REST API (operations are defined in `openapi.json` or `swagger.json`). The subflow filename must match the operation's `operationId` and use the `.subflow` extension.
- IF a REST API project contains a `.subflow` file that contains a Compute node then you MUST also create a corresponding `.esql` file with matching module name. Do not create subflows with Compute nodes without also creating their ESQL implementations.

**Every one of these files must be created as explicit file output.** Do not describe the project structure in prose and omit any of them. If a file is listed here and not present in the output, the project is incomplete.

## `.project` File Requirements for a REST API project

**Use the following example `.project` file.** Replace `PROJECT_NAME` with the actual project folder name. Keep exactly the three `<nature>` entries shown below; do not add or remove entries.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
	<name>PROJECT_NAME</name>
	<comment></comment>
	<projects>
	</projects>
	<buildSpec>
		<buildCommand>
			<name>com.ibm.etools.mft.restapi.ui.restApiBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.json.builder.JSONBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.mbprojectbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mlibdfdlbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.adapters.adapterbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.sca.scabuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mbprojectresourcesbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.esql.lang.esqllangbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.map.builder.mslmappingbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowxsltbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.decision.service.ui.decisionservicerulebuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.pattern.capture.PatternBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.restapi.ui.restApiDefinitionsBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.policy.ui.policybuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.msg.assembly.messageAssemblyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.dfdlqnamevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.bar.ext.barbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.unittest.ui.TestCaseBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibresourcevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.policy.ui.PolicyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
	</buildSpec>
	<natures>
		<nature>com.ibm.etools.mft.restapi.ui.Nature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.applicationNature</nature>
	</natures>
</projectDescription>
```

## `.settings` Requirements for a REST API project
**The `.settings/org.eclipse.core.resources.prefs` file must contain the following exact content verbatim:**

```properties
eclipse.preferences.version=1
encoding/<project>=UTF-8
```

## `restapi.descriptor` Requirements for a REST API project
**Use the following complete `restapi.descriptor` in the project root.** Replace `PROJECT_NAME` with the actual project folder name.
- For each operation in a REST API you must add an associated `ns2:operations` element.
  - For example for an operation named `createWidget` you must add `<ns2:operation name="createWidget" implementation="createWidget.subflow"/>`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns2:restapiDescriptor xmlns="http://com.ibm.etools.mft.descriptor.base" xmlns:ns2="http://com.ibm.etools.mft.descriptor.restapi" definitionType="openapi_3" definitionFile="openapi.json" implementation="gen/PROJECT_NAME.msgflow" https="false" definitionWithExtRef="false" faultFormat="JSON">
    <ns2:operations/>
    <ns2:errorHandlers/>
</ns2:restapiDescriptor>
```



## Example REST API project 
- When creating a REST API project note the example [`skills/shared/ExampleAPI`](ExampleAPI)
- When creating `.msgflow` content in a REST API project note the example [`skills/shared/ExampleAPI/gen/ExampleAPI.msgflow`](ExampleAPI.msgflow)

## When to Create a Shared Library or a Static Library Project
- If the user asks to create a project for sharing resources across many applications then create either a new Shared Library project or a new Static Library project.
- If the user does not provide a project name, ask them for one.
- If you use a shared library and then if a shared library is updated, the changes are immediately picked up by all referencing applications.
- If you use a static library to contain resources, then each application that references that static library is deployed with its own private copy of that library.
- If a static library is updated, each application that references it must be repackaged and redeployed with the updated static library.
- If the shared library will contain ESQL files, you MUST also consult `skills/ace-esql/SKILL.md` for ESQL file placement rules based on BROKER SCHEMA declarations.

## Required Files in Shared Library Projects
An ACE Toolkit Shared Library project must contain:
- a `.project` file in the project root
- a `library.descriptor` file in the project root
- a `.settings` directory
- a `.settings/org.eclipse.core.resources.prefs` file

## Required Files in Static Library Projects
An ACE Toolkit Static Library project must contain:
- a `.project` file in the project root
- a `library.descriptor` file in the project root
- a `.settings` directory
- a `.settings/org.eclipse.core.resources.prefs` file

## `.project` File Requirements for a Shared Library project

**Use the following example `.project` file.** Replace `PROJECT_NAME` with the actual project folder name. Do not add, remove, or modify any `<nature>` entries — the file must contain exactly the three natures shown and no others.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
	<name>PROJECT_NAME</name>
	<comment></comment>
	<projects>
	</projects>
	<buildSpec>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibresourcevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.policy.ui.PolicyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.ui.editor.connectorServiceBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.ui.editor.connectorEventBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.uri.sharedlibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.mbprojectbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mlibdfdlbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.adapters.adapterbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.sca.scabuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mbprojectresourcesbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.esql.lang.esqllangbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.map.builder.mslmappingbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowxsltbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.decision.service.ui.decisionservicerulebuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.pattern.capture.PatternBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.json.builder.JSONBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.restapi.ui.restApiDefinitionsBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.policy.ui.policybuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.msg.assembly.messageAssemblyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.dfdlqnamevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.bar.ext.barbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.unittest.ui.TestCaseBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
	</buildSpec>
	<natures>
		<nature>com.ibm.etools.msgbroker.tooling.libraryNature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.sharedLibraryNature</nature>
	</natures>
</projectDescription>
```
## `.settings` Requirements for a Shared Library project
**The `.settings/org.eclipse.core.resources.prefs` file must contain the following exact content verbatim:**

```properties
eclipse.preferences.version=1
encoding/<project>=UTF-8
```

## `library.descriptor` Requirements for a Shared Library project
**Use the following complete `library.descriptor` in the project root.**

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns2:libDescriptor xmlns="http://com.ibm.etools.mft.descriptor.base" xmlns:ns2="http://com.ibm.etools.mft.descriptor.lib" type="com.ibm.etools.msgbroker.tooling.sharedLibraryNature">
    <references/>
</ns2:libDescriptor>
```

## `.project` File Requirements for a Static Library project

**Use the following example `.project` file.** Replace `PROJECT_NAME` with the actual project folder name. Do not add, remove, or modify any `<nature>` entries — the file must contain exactly the two natures shown and no others.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
	<name>PROJECT_NAME</name>
	<comment></comment>
	<projects>
	</projects>
	<buildSpec>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.applibresourcevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.policy.ui.PolicyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.ui.editor.connectorServiceBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.connector.ui.editor.connectorEventBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.uri.sharedlibbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.applib.mbprojectbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mlibdfdlbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.adapters.adapterbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.sca.scabuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.mbprojectresourcesbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.esql.lang.esqllangbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.map.builder.mslmappingbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowxsltbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.flow.msgflowbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.decision.service.ui.decisionservicerulebuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.pattern.capture.PatternBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.json.builder.JSONBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.restapi.ui.restApiDefinitionsBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.policy.ui.policybuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.msg.assembly.messageAssemblyBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.msg.validation.dfdl.dfdlqnamevalidator</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.bar.ext.barbuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
		<buildCommand>
			<name>com.ibm.etools.mft.unittest.ui.TestCaseBuilder</name>
			<arguments>
			</arguments>
		</buildCommand>
	</buildSpec>
	<natures>
		<nature>com.ibm.etools.msgbroker.tooling.libraryNature</nature>
		<nature>com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature</nature>
	</natures>
</projectDescription>
```

## `.settings` Requirements for a Static Library project
**The `.settings/org.eclipse.core.resources.prefs` file must contain the following exact content verbatim:**

```properties
eclipse.preferences.version=1
encoding/<project>=UTF-8
```

## `library.descriptor` Requirements for a Static Library project
**Use the following example `library.descriptor` in the project root.**

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns2:libDescriptor xmlns="http://com.ibm.etools.mft.descriptor.base" xmlns:ns2="http://com.ibm.etools.mft.descriptor.lib">
    <references/>
</ns2:libDescriptor>
```

## Output Note
If a new project is created (whether it is an Application or a REST API), include this note in the final response:

"If you are working in the ACE Toolkit then to see the results and do further work with the generated project in the Application Development view, use the menu option File > Import > Existing Projects into Workspace."

## Version Notes
For version-specific schema or project structure differences, refer to `skills/shared/ace-versions.md`.

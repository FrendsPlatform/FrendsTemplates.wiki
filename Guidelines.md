# Template Development Approach and Standards

## Template Naming Conventions

### Template names

Template names should be descriptive and understandable for non-technical users.

Example:

> Send Email Alert When A Product Is Sold With Too Little EBIT".

### Template descriptions

#### Short description

Short description of the template is written inside Frends UI as process description

Template descriptions should elaborate on the use case and be formatted using Markdown.

Example:

> This process will retrieve a **Json file** from the specified **SFTP** server.
>
> It will take the contents of of the file and use it to  create an **MS SQL Server** update statement. It will then execute the statement on the specified **MS SQL Server**.

#### Long description

Long description should be written to `long-description.md` file. They should include a more elaborate and detailed description of the process. Example can be found [here](https://github.com/FrendsPlatform/FrendsTemplates/blob/main/Example/FTP/Save%20FTP%20files%20to%20local%20disk/long-description.md).

- Long description must include an overall SVG snapshot of the template
- It also must include the following sections:
  - General introduction to the template (without a header)
  - Prerequisites
  - Implementation and Usage Notes
  - Error Handling
  - Template Variables

### Tags

Template tags should be a categorization similar to that of tasks.frends.com currently. This will be used to group templates in different views to allow users to find similar templates according to the category.

Example:

> "Cloud", "Azure", "Storage" ,”SFTP”, “MS SQL”.

### Template versioning

Template versioning follows standard practices:

- Major version bump for breaking changes.
- Minor version bump for non-breaking changes.

## General

### .NET 8.0

The target framework for processes should always be .NET 8.0.

### Variable names

Template process variables (and any variables created inside process) should start with capital letters and local variables should start with lower-case letters. This way they are easily distinguishable during development.

### Naming elements

Task names and other element's names (ifs, foreach loops etc) should use normal punctuation and capitalisation. So write "Upload file to SFTP server" and **not** "Upload File to SFTP Server".

### C# Code

Try to avoid large blocks of C# code in Code elements, make the process as low-code/no-code as possible.

### Tasks

Make use of Frends tasks to do the processing where possible.

### Subprocess

Subprocesses are not allowed.

### Trigger Parameters

Do not use Trigger parameters. The use of trigger parameters would mean that the customer would have to set the values to be specific to them and then recompile the process.

### Environment Variables

Do not use Environment variables. Their use would make the process  environment specific, customers would need to setup and configure the Environment variables specific to them.

### Process Variables

**Process variables are to be used instead of Trigger parameters and Environments variables.** This will ensure that when a customer creates a process from a template they will just need to configure the Process variables to suit their requirements.

### Return Values

Template return values should be a textual statement that makes sense to the business user containing relevant business information about the execution of the Template.

Example Error Return:
> “An error occurred sending Sales Orders to Dynamics 365. Please contact support.” 

Example Successful Return:
> “Sales Orders successfully sent to Dynamics 365.”

In the case of HTTP triggering utilize the Intermediate Return shape for technical response and also include a more traditional return shape for the kind of responses mentioned above.

Note - Queue triggers will not support this right now, so return the actual message.

### Documentation

The templates should have additional documentation built into the process picture such as:
- Task descriptions as tooltips.
- Annotations for the process flow where it makes sense and is appropriate.
- Annotations for messages and data sources according to BPMN 2.0 standards.

## Error Handling

### Unhandled and Technical Errors

Unhandled and Technical errors should have the task name and possibly task type to generate a std. error message for the user. The error itself will be handled outside of the Template and the Template developer does not need to worry about it.

### Transient Errors

Unhandled/technical/transient errors should generate standard error messages for users, with the task name and type provided. Template developers need not concern themselves with this aspect.

Examples of technical/transient errors: SQL database connection timeouts, HTTP host unavailable etc.

### Business Logic Errors

For business/managed errors a similar logic to the template return values described above should be adopted. For example, in case input data is invalid you should throw an exception stating that the data was invalid.

Examples of business logic errors: invalid data in input, remote service returning a logical error (e.g. customer data update rejected) etc.

## Template Portal Considerations

- Each template should include an .svg picture depicting the process.
- Descriptive marketing text should outline the template's functionality.
  - Utilize a GPT assistant to generate consistent marketing text for each template, using the process picture and additional prompts from users.

## Submitting the Template for Review

After template development is done inside Frends UI you should create a branch with you template, along with additional documentation and metadata and submit a pull request to main branch of the FrendsTemplates repository. The pull request should contain the following files:

- **long-description.md** - contains full template description along with intro, usage, configuration options and any other relevant information. This is used by the Template Portal.
- **assets/*** - this folder can contain any images or assets used in the *long-description.md* file.
- **process.json** - the template itself
- **metadata.json** - the template metadata, including its name, version and any integrated systems, that cannot be deducted by looking at the tasks used in the process.

Metadata.json contents should be as follows:
```
{ 
  "name": "Excel to Gmail",
  "version": "1.0.1",
  "tags": [
    "AWS",
    "Cloud",
    "Storage"
  ],
  "additionalSystemsUsed": [
    "System1",
    "System2"
  ]
}
```

Note that additional systems should include only those systems, which do not have a Frends own task. E.g. if you use Azure Blob Storage via HTTP (and not via Frends task) - you should include that system to additional systems in metadata - this way we can later detect that Azure Blob Storage is used inside the template.

## Overall Working Process

- Roadmap is defined
- Project board is filled with backlog
- Closest to implementation templates get groomed
- Templates (issues) get assigned to people for implementation
- After implementation the templates submitted for review by another team member
  - The review should include a link to Frends process
- Problems in implementation are solved during the review process
  - Reviewer check that all template best practices are met
- Template is released after the review is completed

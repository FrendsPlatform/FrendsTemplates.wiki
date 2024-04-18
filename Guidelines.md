# Template Naming Conventions

## Template names

Template names should be descriptive and understandable for non-technical users.

Example:

> Send Email Alert When A Product Is Sold With Too Little EBIT".

## Template descriptions

### Short description

Short description of the template is written inside Frends UI as process description

Template descriptions should elaborate on the use case and be formatted using Markdown.

Example:

> This process will retrieve a **Json file** from the specified **SFTP** server.
>
> It will take the contents of of the file and use it to  create an **MS SQL Server** update statement. It will then execute the statement on the specified **MS SQL Server**.

### Long description

Long description should be written to `long-description.md` file. They should include a more elaborate and detailed description of the process. TODO: Example.

## Tags

Template tags should be a categorization similar to that of tasks.frends.com currently. This will be used to group templates in different views to allow users to find similar templates according to the category.

Example:

> "Cloud", "Azure", "Storage" ,”SFTP”, “MS SQL”.

## Template versioning

Template versioning follows standard practices:

- Major version bump for breaking changes.
- Minor version bump for non-breaking changes.

# Template Return Values

- Return values should be a clear statement for business users, conveying relevant information about the template's execution.
- For HTTP triggering, utilize Intermediate Return shape for technical response, alongside a traditional return shape for business reports.
- Queue triggers currently only support returning the actual message.

# Template Error Handling

- Unhandled/technical/transient errors should generate standard error messages for users, with the task name and type provided. Template developers need not concern themselves with this aspect.
- For business/managed errors, follow similar logic to template return values.

# Template Portal Considerations

- Each template should include an .svg picture depicting the process.
- Descriptive marketing text should outline the template's functionality.
  - Utilize a GPT assistant to generate consistent marketing text for each template, using the process picture and additional prompts from users.

# Technical Requirements

- Templates should adhere to .NET 8.0 standards.
- Use only official, non-legacy tasks in templates.

# Overall Working Process

- Roadmap is defined
- Project board is filled with backlog
- Closest to implementation templates get groomed
- Templates (issues) get assigned to people for implementation
- After implementation the templates submitted for review by another team member
  - The review should include a link to Frends process
- Problems in implementation are solved during the review process
  - Reviewer check that all template best practices are met
- Template is released after the review is completed

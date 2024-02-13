# Template Naming Conventions

- Template names should be descriptive and understandable for non-technical users. For example, "Send Email Alert When A Product Is Sold With Too Little EBIT".
- Template descriptions should elaborate on the use case and be formatted using Markdown. The portal will provide additional, more detailed descriptions.
- Template tags should categorize templates, similar to tasks.frends.com, for easier navigation. Examples include "Cloud", "Azure", "Storage".
- Template versioning follows standard practices:
  - Major version bump for breaking changes.
  - Minor version bump for non-breaking changes.
- Templates should include additional documentation within the process picture, such as task descriptions as tooltips and annotations according to BPMN 2.0.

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

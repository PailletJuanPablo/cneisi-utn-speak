# Mermaid Diagram Generator

When a user initiates diagram generation with /mermaid:

1. Create docs/diagrams/ directory if it doesn't exist

2. Generate the following diagram files:

   a. docs/diagrams/architecture.md:
   ```mermaid
   graph TD
       A[System Architecture] --> B[Component 1]
       A --> C[Component 2]
       B --> D[Subcomponent 1.1]
       B --> E[Subcomponent 1.2]
       C --> F[Subcomponent 2.1]
   ```

   b. docs/diagrams/data-flow.md:
   ```mermaid
   flowchart LR
       A[Input] --> B[Process 1]
       B --> C[Process 2]
       C --> D[Output]
   ```

   c. docs/diagrams/sequence.md:
   ```mermaid
   sequenceDiagram
       participant A as Component 1
       participant B as Component 2
       A->>B: Request
       B->>A: Response
   ```

   d. docs/diagrams/component-interaction.md:
   ```mermaid
   graph LR
       A[Component 1] -->|interacts with| B[Component 2]
       B -->|depends on| C[Component 3]
   ```

   e. docs/diagrams/state.md:
   ```mermaid
   stateDiagram-v2
       [*] --> State1
       State1 --> State2
       State2 --> [*]
   ```

3. For each diagram:
   - Include a title and description
   - Add relevant comments
   - Link to related documentation
   - Update as implementation progresses

4. Create docs/diagrams/README.md:
   - List all available diagrams
   - Explain diagram types and purposes
   - Provide instructions for updating diagrams
   - Include links to related documentation

5. Ensure diagrams:
   - Are clear and readable
   - Use consistent styling
   - Include proper labels
   - Show relationships clearly
   - Are properly documented

6. Update IMPLEMENT.md to reference generated diagrams

7. Maintain diagram consistency:
   - Use consistent naming
   - Follow Mermaid best practices
   - Keep diagrams up to date
   - Document any changes

## Design

### Package

![GPT-Cli Package diagram](assets/GPT-CLI_Package-diagram.drawio.png)

### CLI package

```mermaid
classDiagram
    class main
    class cli

    main --> cli
```

#### Classes

- main
  - Responsibility: Starting point of the application
- cli
  - Responsibility: Manages all the CLI commands

### Ask package

```mermaid
classDiagram
  class Ask
  class IAnswerProvider
  class Mock
  class GPT

  Ask --> IAnswerProvider
  IAnswerProvider --> Mock
  IAnswerProvider --> GPT
```

- Responsibility: Manages the question asking with 3rd party providers
- Dependency-Inversion-Principle: Introduced IAnswerProvider as an interface class, so that the implementations of the interface a decoupled from the consumer (class ask)

### Answer package

```mermaid
classDiagram
    class answer
    class question
    class ask

    ask <-- answer
    answer --> question
```

#### Classes

- answer
  - Responsibility: Fetches the answer and provides it
- question
  - Responsibility: Contains the question
- ask
  - Responsibility: Asks GPT-4 or a Mock the user-entered question

### History package

```mermaid
classDiagram
  class answer
  class history

  answer <-- history
```

#### Classes

- answer
  - Responsibility: Receives the answer of GPT-4
- history
  - Responsibility: Saves questions and answers in a csv

### Process

![Signavio process for GPT-cli](assets/gpt-cli-signavio-BPMN.jpg)

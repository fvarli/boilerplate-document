# Architecture Diagrams

This directory contains various architecture diagrams using PlantUML and other diagram-as-code tools.

## Tools

### PlantUML
PlantUML is a component that allows you to create UML diagrams from plain text descriptions. It supports various diagram types:
- Sequence diagrams
- Use case diagrams
- Class diagrams
- Component diagrams
- Deployment diagrams
- State diagrams
- Timing diagrams

### How to View PlantUML Diagrams

**Option 1: Online Viewer**
- Go to [PlantUML Online Server](http://www.plantuml.com/plantuml/uml/)
- Copy and paste the diagram code

**Option 2: VS Code Extension**
- Install "PlantUML" extension
- Open `.puml` file and press `Alt+D` to preview

**Option 3: Command Line**
```bash
# Install PlantUML
brew install plantuml  # macOS
sudo apt-get install plantuml  # Ubuntu

# Generate PNG from .puml file
plantuml diagram.puml

# Generate SVG (better for docs)
plantuml -tsvg diagram.puml
```

**Option 4: Docker**
```bash
docker run --rm -v $(pwd):/data plantuml/plantuml diagram.puml
```

## Diagrams in This Directory

- `sequence-user-authentication.puml` - User authentication flow
- `sequence-order-processing.puml` - Order creation and payment flow
- `component-api-architecture.puml` - API component structure
- `deployment-production.puml` - Production infrastructure
- `class-domain-model.puml` - Domain model class diagram
- `state-order-lifecycle.puml` - Order state machine

## Diagram Standards

### Styling
All diagrams use consistent styling defined in `style.iuml` which can be included:
```plantuml
!include style.iuml
```

### Colors
- **System boundary:** Blue (#1168bd)
- **External systems:** Gray (#999999)
- **Actors:** Dark blue (#08427b)
- **Success flows:** Green
- **Error flows:** Red
- **Alternative flows:** Orange

### Naming Conventions
- Use descriptive names: `sequence-user-authentication.puml` not `seq1.puml`
- Include version in filename if diagram changes significantly
- Use lowercase with hyphens: `my-diagram.puml`

## Integration with Documentation

Diagrams can be embedded in Markdown documentation:

```markdown
![User Authentication Flow](diagrams/sequence-user-authentication.svg)
```

Or converted to base64 and embedded directly:
```markdown
![diagram](data:image/svg+xml;base64,...)
```

## References

- [PlantUML Official Site](https://plantuml.com/)
- [PlantUML Cheat Sheet](https://ogom.github.io/draw_uml/plantuml/)
- [Real World PlantUML](https://real-world-plantuml.com/)

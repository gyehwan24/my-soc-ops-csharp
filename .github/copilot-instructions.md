# Soc Ops — VS Code GitHub Copilot Agent Lab

## Mandatory Development Checklist
Before any code changes, agents MUST:
- Lint: `dotnet format --check SocOps/SocOps.csproj`
- Build: `dotnet build SocOps/SocOps.csproj`  
- Test: Manual browser testing (no automated tests yet)

## Code Style
- C# Blazor patterns, PascalCase classes, camelCase variables
- Use CSS utilities from `wwwroot/css/app.css` (see `.github/instructions/css-utilities.instructions.md`)

## Architecture  
- Blazor WASM bingo game
- Components: `SocOps/Components/` (BingoBoard, BingoSquare)
- Services: `SocOps/Services/` (BingoGameService, BingoLogicService)
- Models: `SocOps/Models/`, Data: `SocOps/Data/`

## Conventions
- Razor components with DI services
- Click handlers for bingo squares, modal confirmations
- See `workshop/` guides and `.github/instructions/frontend-design.instructions.md` for design tasks

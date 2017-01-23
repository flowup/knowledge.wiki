# Git-flow style


## Commit messages

### Format
`<type>(<scope>): <subject>`

### Types
- **feat**: a new feature
- **fix**: a bug fix
- **docs**: documentation only changes
- **style**: changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc.)
- **refactor**: a code change that neither fixes a bug nor adds a feature
- **perf**: a code change that improves performance
- **test**: adding missing tests or correcting existing tests
- **build**: changes that affect the build system or external dependencies (example scopes: `gulp`, `npm`)
- **ci**: changes to our CI configuration files and scripts
- **chore**: other changes that do not modify `src` or test files

### Examples:
- `fix(login): signing by pressing enter on username/pass input is now possible`
- `feat(translate): added translations module with lang changing and small demo`

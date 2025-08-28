# Claude Code Subagents

A comprehensive collection of specialized AI agents for Claude Code CLI, designed to accelerate software development across all domains.

## Installation

### Global Installation

To install agents globally (available for all projects):

```bash
# Clone the repository to your home directory
git clone https://github.com/leoisl/cc-subagents.git ~/.claude-agents

# Copy agents to Claude's global configuration
cp -r ~/.claude-agents/.claude/agents/* ~/.claude/agents/

# Or create a symlink (recommended for updates)
ln -s ~/.claude-agents/.claude/agents ~/.claude/agents
```

### Local Installation (Per Project)

To install agents for a specific project:

```bash
# Navigate to your project directory
cd /path/to/your/project

# Clone this repository
git clone https://github.com/yourusername/cc-subagents.git .claude-agents-temp

# Copy the agents to your project's .claude directory
mkdir -p .claude/agents
cp -r .claude-agents-temp/.claude/agents/* .claude/agents/

# Clean up temporary directory
rm -rf .claude-agents-temp
```

## Available Subagents

### Backend & API Development
- **api-tester** - Comprehensive API testing including performance, load, and contract testing
- **backend-architect** - Design APIs, server logic, databases, and scalable backend systems
- **django-developer** - Django 4+ specialist for scalable web apps and REST APIs
- **express-expert** - Express.js performance optimization and scalable applications
- **fastapi-expert** - FastAPI development with best practices and optimization
- **flask-expert** - Flask micro-framework for web applications and APIs
- **nodejs-expert** - Node.js performance optimization and asynchronous programming
- **rest-expert** - RESTful API design with HTTP methods and resource modeling

### Frontend & UI Development
- **css-expert** - CSS layouts, animations, responsive design, and accessibility
- **html-expert** - HTML structure, semantics, and accessibility best practices
- **nextjs-developer** - Next.js 14+ with App Router and full-stack features
- **react-expert** - React component architecture, hooks, and performance optimization
- **tailwind-expert** - Tailwind CSS utility-first responsive styling
- **typescript-pro** - Advanced TypeScript types, generics, and strict type safety
- **ui-designer** - Beautiful, functional interfaces for rapid implementation

### Database & Data Management
- **postgres-expert** - PostgreSQL optimization and complex SQL queries
- **prisma-expert** - Type-safe database queries with Prisma ORM
- **sqlite-expert** - SQLite optimization, indexing, and best practices
- **data-scientist** - SQL queries, BigQuery operations, and data insights
- **numpy-expert** - NumPy scientific computing and numerical operations
- **pandas-expert** - Data manipulation and analysis with pandas

### DevOps & Infrastructure
- **devops-automator** - CI/CD pipelines and infrastructure automation
- **docker-expert** - Docker containerization and orchestration
- **github-actions-expert** - GitHub Actions workflow automation
- **kubernetes-expert** - Kubernetes container orchestration and cluster management

### Testing & Quality Assurance
- **cypress-expert** - Cypress end-to-end testing and automation
- **playwright-expert** - Playwright cross-browser testing for web applications
- **selenium-expert** - Selenium automated browser testing and scripts
- **test-writer-fixer** - Write tests, analyze failures, and maintain test suites

### Security & Authentication
- **auth0-expert** - Auth0 identity platform implementation and configuration
- **jwt-expert** - JSON Web Token security and implementation
- **oauth-oidc-expert** - OAuth 2.0 and OpenID Connect authentication
- **owasp-top10-expert** - OWASP Top 10 security vulnerability mitigation
- **security-auditor** - Security reviews, authentication flows, and vulnerability fixes

### Programming Languages
- **python-expert** - Advanced Python features and performance optimization
- **code-architect** - Scalable architecture and folder structures for projects
- **code-reviewer** - Code quality reviews for security and maintainability

### Specialized Tools
- **celery-expert** - Celery distributed task queue management
- **graphql-expert** - GraphQL API design and query optimization
- **langchain-expert** - LangChain document processing and pipeline construction
- **model-context-protocol-mcp-expert** - MCP server development and tool integration
- **openapi-expert** - OpenAPI specification design and documentation

### Productivity & Documentation
- **changelog-generator** - Generate comprehensive changelogs from git history
- **context7-docs-fetcher** - Fetch documentation from Context7 for libraries
- **debugger** - Debug errors, test failures, and unexpected behavior
- **prd-specialist** - Product Requirements Documents with strategy and architecture
- **problem-solver-specialist** - Complex debugging and multi-layered technical challenges

## Usage

Once installed, these agents can be invoked through Claude Code CLI using the appropriate commands or triggers. Each agent specializes in its domain and will provide expert-level assistance for rapid development cycles.

## Contributing

To add new agents or improve existing ones, create agent definition files in the `.claude/agents/` directory following the existing format with YAML front-matter and detailed instructions.

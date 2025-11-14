# CLAUDE.md - AI Assistant Guide for test-repo

## Repository Overview

This is a test repository for Claude Code, designed to experiment with AI-assisted development workflows and best practices.

**Purpose**: Test repository for Claude Code functionality and workflows
**Last Updated**: 2025-11-14
**Repository**: halfmanhalfalligatorhalfshark/test-repo

---

## Codebase Structure

### Current Structure
```
test-repo/
├── .git/              # Git repository metadata
├── README.md          # Repository overview
└── CLAUDE.md          # This file - AI assistant guide
```

### Expected Future Structure
```
test-repo/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Additional documentation
├── .github/           # GitHub workflows and templates
├── README.md          # Project overview
├── CLAUDE.md          # AI assistant guide
└── package.json       # Project dependencies (if Node.js)
```

---

## Development Workflows

### Git Branching Strategy

**Branch Naming Convention**:
- Feature branches: `claude/claude-md-<session-id>`
- All development branches MUST start with `claude/` prefix
- Session ID suffix is required for authentication

**Current Branch**: `claude/claude-md-mhy3jt973axzgmil-013PAzqExTGjKhtMs1rLYAGt`

### Commit Guidelines

1. **Commit Message Format**:
   ```
   <type>: <brief description>

   <detailed explanation if needed>
   ```

2. **Commit Types**:
   - `feat`: New feature
   - `fix`: Bug fix
   - `docs`: Documentation changes
   - `refactor`: Code refactoring
   - `test`: Adding or updating tests
   - `chore`: Maintenance tasks

3. **Best Practices**:
   - Write clear, descriptive commit messages
   - Keep commits focused and atomic
   - Reference issues/PRs when applicable
   - Use imperative mood ("Add feature" not "Added feature")

### Git Push/Pull Protocol

**Push Operations**:
```bash
git push -u origin <branch-name>
```
- CRITICAL: Branch must start with 'claude/' and end with matching session ID
- Retry up to 4 times on network failures (exponential backoff: 2s, 4s, 8s, 16s)
- Push will fail with 403 if branch naming convention is not followed

**Fetch/Pull Operations**:
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```
- Prefer fetching specific branches
- Apply same retry logic for network failures

---

## Key Conventions for AI Assistants

### Task Management

1. **Use TodoWrite Tool**:
   - Create todos for multi-step tasks (3+ steps)
   - Mark tasks as `in_progress` before starting
   - Complete tasks immediately upon finishing
   - Keep only ONE task in_progress at a time

2. **Task States**:
   - `pending`: Not yet started
   - `in_progress`: Currently working on
   - `completed`: Successfully finished

### Code Quality Standards

1. **Security First**:
   - Never introduce OWASP Top 10 vulnerabilities
   - Avoid command injection, XSS, SQL injection
   - Immediately fix any insecure code detected

2. **Code Style**:
   - Follow existing patterns in the codebase
   - Maintain consistent indentation
   - Use meaningful variable and function names
   - Add comments for complex logic

3. **Testing Requirements**:
   - Write tests for new features
   - Ensure existing tests pass before committing
   - Aim for good test coverage

### File Operations

**Prefer Specialized Tools**:
- `Read`: For reading files (not `cat`)
- `Edit`: For modifying files (not `sed/awk`)
- `Write`: For creating files (not `echo >`)
- `Glob`: For finding files by pattern (not `find`)
- `Grep`: For searching code (not `grep/rg`)

**Tool Usage Guidelines**:
- Use `Task` tool with `subagent_type=Explore` for broad codebase exploration
- Run independent tools in parallel when possible
- Never use placeholders in tool parameters

### Communication Style

1. **Be Concise**: Outputs display in CLI; keep responses brief
2. **No Emojis**: Unless explicitly requested
3. **Use Markdown**: GitHub-flavored markdown for formatting
4. **Code References**: Use `file_path:line_number` format
5. **No Echo Commands**: Output communication directly, not via bash

---

## Development Best Practices

### Before Making Changes

1. **Understand the Context**:
   - Read relevant files
   - Search for similar patterns
   - Check existing tests

2. **Plan the Work**:
   - Use TodoWrite for complex tasks
   - Break down into manageable steps
   - Identify dependencies

3. **Verify Environment**:
   - Check current branch
   - Verify git status
   - Ensure working directory is correct

### While Making Changes

1. **Follow Existing Patterns**:
   - Match code style
   - Use similar naming conventions
   - Maintain file organization

2. **Test as You Go**:
   - Run tests after changes
   - Verify functionality
   - Check for regressions

3. **Track Progress**:
   - Update todos in real-time
   - Mark completion immediately
   - Add new tasks as discovered

### After Making Changes

1. **Review Your Work**:
   - Check for security issues
   - Verify test coverage
   - Ensure code quality

2. **Commit & Push**:
   - Write clear commit messages
   - Use proper commit types
   - Push to correct branch

3. **Clean Up**:
   - Remove debugging code
   - Update documentation
   - Clear completed todos

---

## Common Operations

### Creating a New Feature

```bash
# 1. Ensure on correct branch
git status

# 2. Create necessary files
# Use Write tool for new files

# 3. Implement feature
# Use Edit tool for modifications

# 4. Test thoroughly
# Run test suite

# 5. Commit changes
git add .
git commit -m "feat: add new feature description"

# 6. Push to remote
git push -u origin <branch-name>
```

### Fixing a Bug

```bash
# 1. Identify the issue
# Use Grep/Read tools to locate bug

# 2. Write a failing test (if applicable)
# Add test that reproduces the bug

# 3. Fix the bug
# Use Edit tool to make changes

# 4. Verify the fix
# Run tests to confirm fix

# 5. Commit
git commit -m "fix: resolve issue with X"
```

### Updating Documentation

```bash
# 1. Identify what needs updating
# Read existing docs

# 2. Make changes
# Use Edit tool for modifications

# 3. Commit
git commit -m "docs: update documentation for X"
```

---

## Tool Reference

### File Tools
- **Read**: Read file contents
- **Edit**: Make precise string replacements
- **Write**: Create new files
- **Glob**: Find files by pattern
- **Grep**: Search code content

### Execution Tools
- **Bash**: Run shell commands (terminal operations only)
- **Task**: Launch specialized agents for complex tasks

### Management Tools
- **TodoWrite**: Track and manage tasks
- **ExitPlanMode**: Exit planning mode when ready to code

### Web Tools
- **WebFetch**: Fetch and analyze web content
- **WebSearch**: Search the web for information

---

## Troubleshooting

### Git Push Fails with 403

**Cause**: Branch name doesn't match required pattern
**Solution**: Ensure branch starts with `claude/` and includes session ID

### Tests Failing

**Cause**: Code changes broke existing functionality
**Solution**: Review changes, fix issues, ensure tests pass before committing

### Merge Conflicts

**Cause**: Branch diverged from base
**Solution**: Fetch latest changes, resolve conflicts, test thoroughly

---

## Repository-Specific Notes

### Current State (2025-11-14)

- **Status**: Minimal repository with basic structure
- **Main Files**: README.md, CLAUDE.md
- **Active Branch**: `claude/claude-md-mhy3jt973axzgmil-013PAzqExTGjKhtMs1rLYAGt`
- **Last Commit**: 8dbc34e "Initial commit"

### Future Considerations

As this repository grows, update this file to include:
- Technology stack details
- Build/deployment processes
- Environment setup instructions
- Specific coding patterns
- API documentation
- Architecture decisions

---

## Quick Reference

**Essential Commands**:
```bash
# Check status
git status

# View recent commits
git log --oneline -10

# List files
ls -la

# Find files by pattern
# Use Glob tool instead

# Search code
# Use Grep tool instead

# Read file
# Use Read tool instead
```

**Key Principles**:
1. ✅ Use specialized tools over bash commands
2. ✅ Track tasks with TodoWrite for complex work
3. ✅ Commit frequently with clear messages
4. ✅ Test before committing
5. ✅ Follow branch naming conventions
6. ✅ Be security-conscious
7. ✅ Keep communication concise

---

## Updates & Maintenance

This file should be updated when:
- Repository structure changes significantly
- New conventions are established
- Development workflows evolve
- New technologies are added
- Common patterns emerge

**Last Review**: 2025-11-14
**Next Review**: As needed based on repository evolution

---

## Additional Resources

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/)
- [GitHub Issues](https://github.com/anthropics/claude-code/issues) for feedback
- Repository README.md for project-specific information

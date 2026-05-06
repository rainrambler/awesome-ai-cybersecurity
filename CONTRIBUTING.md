
# Contributing Guide

Thank you for your interest in this project! We warmly welcome community contributions to help improve this AI cybersecurity agents resource list.

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING_zh-CN.md)

## How to Participate

### Reporting Issues

If you find broken links, missing projects, or any other issues, please report them by:

1. Searching existing Issues to ensure the problem hasn't already been reported
2. Creating a new Issue with the following information:
   - Clear problem description
   - Related project or resource links
   - Proposed fix (if any)

### Submitting Changes

We accept the following types of contributions:

- Adding new AI security agent projects
- Updating existing project information (versions, licenses, etc.)
- Fixing broken links
- Improving documentation and formatting
- Suggesting new categories or reorganizing existing structure

## Contribution Process

### 1. Fork This Project

Click the **Fork** button in the upper right corner of the GitHub page to create your own copy of the project.

### 2. Clone to Local

```bash
git clone https://github.com/rainrambler/awesome-ai-cybersecurity.git
cd awesome-ai-cybersecurity
```

### 3. Create a Feature Branch

```bash
git checkout -b feature/add-new-agent
# or
git checkout -b fix/update-broken-link
```

### 4. Make Changes

Add or modify content under the appropriate category. Please follow the format below:

#### Adding a New Project

```markdown
| [Project Name](URL) | Brief Description | Language | License |
```

#### Adding a New Category

If you believe a new category is needed, please first submit an Issue to discuss its necessity.

### 5. Test Changes

Before committing, please ensure:

- All links are accessible
- Format is consistent with existing content
- Descriptions are clear and accurate

### 6. Commit Changes

```bash
git add .
git commit -m "Add: Added XXX project - Brief description"
```

Commit message format:

- `Add:` - Add new project
- `Update:` - Update existing project
- `Fix:` - Fix issue
- `Remove:` - Remove project
- `Docs:` - Documentation improvement

### 7. Push Changes

```bash
git push origin feature/add-new-agent
```

### 8. Create Pull Request

1. Open your repository on GitHub
2. Click **Compare & pull request**
3. Fill in the PR description, including:
   - What was added/modified
   - Reason for the change
   - Related Issue number(s) (if any)
4. Click **Create pull request**

## Project Structure

```
awesome-ai-cybersecurity/
├── README.md              # Main documentation
├── CONTRIBUTING.md        # This file
├── LICENSE               # MIT License
├── .github/
│   └── ISSUE_TEMPLATE/   # Issue templates
└── imgs/                 # Image resources (if any)
```

## Content Standards

### Project Addition Criteria

A suitable project should:

- Be related to AI Agents applications in cybersecurity
- Be actively maintained or have an active community
- Provide meaningful value (not a duplicate project)
- Preferably be open source (but quality commercial projects are also accepted)

### Project Information

Each project entry should include:

1. **Project Name** - Clickable link
2. **Description** - One-sentence explanation of the project's purpose
3. **Language** - Primary programming language used
4. **License** - Open source license type

### Quality Requirements

- Descriptions should be concise, no more than 30 words
- Avoid subjective evaluation words (such as "best")
- Ensure links point directly to the project homepage or repository
- Use correct license identifiers

## FAQ

### Q: Can commercial projects be added?

Yes. If a commercial project has significant impact in the AI security field, it is welcome to be added. However, please prioritize adding open source projects.

### Q: How to update project information?

Simply submit a PR with the updated information. If a project has stopped being maintained, please indicate the reason.

### Q: Can I add my own developed project?

Yes, but please ensure the project has practical value and fits the theme of this list. Also disclose your affiliation in the PR.

### Q: What should I do if I find broken links?

Please submit an Issue or directly create a PR to remove or update the link.

## Code of Conduct

Please respect all contributors and maintain friendly and professional communication. We welcome people of all backgrounds and skill levels to participate.

---

Thank you again for your contribution! Every commit is essential to improving this project.

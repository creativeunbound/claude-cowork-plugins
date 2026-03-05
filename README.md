# Claude Cowork Plugins Collection

A curated collection of Claude Cowork plugins from across the ecosystem.

## What are Claude Cowork Plugins?

Claude Cowork plugins extend Claude's capabilities for specific roles and workflows. They're file-based (markdown + JSON) with no coding required, making them easy to create and customize.

**Learn more:**
- [Official Plugin Documentation](https://code.claude.com/docs/en/plugins)
- [Create Your Own Plugin](https://code.claude.com/docs/en/plugins)
- [Plugin Marketplace](https://claude.com/plugins)

## Plugin Collection

### Official Plugins

#### [Anthropic Knowledge Work Plugins](./plugins/anthropics-knowledge-work/)
**Source:** [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

Official plugins from Anthropic covering various professional roles:
- **Sales** - Prospect research, deal prep, pipeline review
- **Marketing** - Content creation, campaign planning, performance analysis
- **Finance** - Journal entries, reconciliation, financial statements
- **Legal** - Contract review, NDA triage, compliance workflows
- **Data Analysis** - SQL queries, dataset exploration, visualizations
- **Product Management** - Feature specs, roadmaps, user research
- **Customer Support** - Ticket triage, response drafting, knowledge base
- **Engineering** - Development workflows and best practices
- **Design** - Design workflows and collaboration

### Community Plugins

#### [Founder Skills](./plugins/lool-founder-skills/)
**Source:** [lool-ventures/founder-skills](https://github.com/lool-ventures/founder-skills)

Plugin focused on startup founder workflows and skills.

## Installation

### Using Git Submodules (Recommended for Developers)

```bash
# Clone with all plugins
git clone --recursive https://github.com/creativeunbound/claude-cowork-plugins.git

# Or if already cloned, initialize submodules
git submodule update --init --recursive
```

### Manual Installation

1. Browse the `plugins/` directory
2. Navigate to the specific plugin you want
3. Follow the plugin's individual installation instructions
4. Or copy the plugin directory to your `.claude/plugins/` folder

### Using Individual Plugins

Each plugin can be installed directly from its source repository:

```bash
# Example: Install Anthropic's knowledge work plugins
gh repo clone anthropics/knowledge-work-plugins ~/.claude/plugins/knowledge-work

# Example: Install founder skills
gh repo clone lool-ventures/founder-skills ~/.claude/plugins/founder-skills
```

## Contributing

Have a Claude Cowork plugin to share? Submit a PR:

1. Fork this repository
2. Add your plugin as a git submodule: `git submodule add <your-plugin-repo-url> plugins/<plugin-name>`
3. Update this README with plugin details
4. Submit a pull request

### Plugin Submission Guidelines

- Plugin must be in a public GitHub repository
- Include clear documentation (README with usage instructions)
- Follow the [official plugin structure](https://code.claude.com/docs/en/plugins)
- Open source license preferred (MIT, Apache 2.0, etc.)

## Plugin Categories

As this collection grows, plugins will be organized by category:
- **Development** - Engineering, DevOps, testing
- **Business** - Sales, marketing, finance
- **Legal & Compliance** - Contract review, legal research
- **Creative** - Design, content creation, writing
- **Data & Analytics** - Data analysis, visualization, reporting
- **Productivity** - Task management, workflow automation
- **Research** - Academic, market research, competitive analysis

## Resources

- [Claude Cowork Documentation](https://code.claude.com/docs/)
- [Plugin Creation Guide](https://code.claude.com/docs/en/plugins)
- [Official Plugin Marketplace](https://claude.com/plugins)
- [Community Discussions](https://github.com/creativeunbound/claude-cowork-plugins/discussions)

## License

This collection repository is MIT licensed. Individual plugins maintain their own licenses - check each plugin's directory for details.

## Acknowledgments

Special thanks to:
- [Anthropic](https://anthropic.com) for creating Claude Cowork and the plugin ecosystem
- All plugin creators contributing to the community
- Everyone helping curate and maintain this collection

# Deep Research Clone

A multi-agent AI system for automated research and email optimization using Microsoft's AutoGen framework. This project demonstrates two distinct AI agent teams: one for comprehensive web research and another for email optimization.

## 🚀 Features

### 1. Deep Research Team

An intelligent research system that automatically:

- **Plans research strategies** with focused topics and search queries
- **Conducts web searches** using Firecrawl API for content extraction
- **Analyzes and synthesizes** information from multiple sources
- **Generates comprehensive reports** with executive summaries, analysis, and citations
- **Quality assurance** with gap identification and user feedback loops

### 2. Email Optimizer Team

A collaborative email enhancement system featuring:

- **Clarity optimization** - eliminates ambiguity and improves readability
- **Tone refinement** - adjusts emotional resonance and professionalism
- **Persuasion enhancement** - improves call-to-actions and argument structure
- **Content synthesis** - integrates all improvements into a unified draft
- **Quality evaluation** - final review for professional standards

## 🛠️ Technology Stack

- **Python 3.13+**
- **Microsoft AutoGen** - Multi-agent conversation framework
- **OpenAI GPT-4o-mini** - Language model for agent reasoning
- **Firecrawl API** - Web scraping and content extraction
- **Jupyter Notebooks** - Interactive development environment

## 📦 Installation

### Prerequisites

- Python 3.13 or higher
- OpenAI API key
- Firecrawl API key

### Setup

1. Clone the repository:

```bash
git clone <repository-url>
cd deep-research-clone
```

1. Install dependencies using uv:

```bash
uv sync
```

1. Set up environment variables:

```bash
# Create .env file
echo "OPENAI_API_KEY=your_openai_api_key_here" > .env
echo "FIRECRAWL_API_KEY=your_firecrawl_api_key_here" >> .env
```

## 🎯 Usage

### Deep Research Team

The research team can be used to investigate any topic comprehensively:

```python
# Run the research team
await Console(
    team.run_stream(task="Research about the new development in Nuclear Energy")
)
```

**Research Workflow:**

1. **Research Planner** - Creates focused research plan with core topics and search queries
2. **Research Agent** - Executes web searches and extracts content
3. **Research Enhancer** - Identifies critical gaps (used sparingly)
4. **Research Analyst** - Writes comprehensive research report
5. **Quality Reviewer** - Validates completeness and saves report to `report.md`
6. **User Proxy** - Handles human feedback and approval

### Email Optimizer Team

The email optimizer enhances any email through collaborative refinement:

```python
# Run the email optimizer
await Console(
    team.run_stream(task="Your email content here")
)
```

**Optimization Workflow:**

1. **Clarity Agent** - Improves clarity and eliminates redundancy
2. **Tone Agent** - Adjusts emotional tone and professionalism
3. **Persuasion Agent** - Enhances persuasive elements and call-to-actions
4. **Synthesizer Agent** - Integrates all improvements into unified draft
5. **Critic Agent** - Performs final quality evaluation

## 📁 Project Structure

```text
deep-research-clone/
├── deep-research-team.ipynb    # Research agent team implementation
├── email-optimizer-team.ipynb  # Email optimization agent team
├── tools.py                    # Utility functions (web search, report saving)
├── report.md                   # Generated research reports
├── pyproject.toml             # Project dependencies and configuration
├── uv.lock                    # Dependency lock file
└── README.md                  # This file
```

## 🔧 Configuration

### Dependencies

The project uses the following key dependencies:

- `autogen>=0.9.7` - Core AutoGen framework
- `autogen-agentchat>=0.7.2` - Agent chat functionality
- `autogen-ext[openai]>=0.7.2` - OpenAI integration
- `firecrawl-py==2.16.5` - Web scraping capabilities
- `python-dotenv>=1.1.1` - Environment variable management

### Agent Configuration

Both teams use GPT-4o-mini for cost-effective agent reasoning. The research team uses a selector-based approach for dynamic agent selection, while the email optimizer uses a round-robin approach for collaborative editing.

## 📊 Example Output

### Research Report

The system generates comprehensive research reports with:

- Executive summaries
- Background and current state analysis
- Key insights and trends
- Future outlook
- Proper source citations

### Email Optimization

The email optimizer transforms basic messages into professional, persuasive communications with improved clarity, tone, and effectiveness.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

License information not specified. Please check with the project maintainers for licensing details.

## 🙏 Acknowledgments

- Microsoft AutoGen team for the multi-agent framework
- OpenAI for language model capabilities
- Firecrawl for web scraping services

## 📞 Support

For questions, issues, or contributions, please open an issue in the repository or contact the project maintainers.

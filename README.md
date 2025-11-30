# 🤖 Multi-Agent Document Automation System

## 📋 Overview

A comprehensive **Multi-Agent System** built with Google's Agent Development Kit (ADK) that automatically analyzes CSV/Excel files using specialized AI agents working together. This system demonstrates advanced agentic architecture with orchestration, delegation, and collaborative intelligence.

## 🌟 Key Features

### ✨ **5 Specialized Agents**
1. **📁 File Reader Agent** - Loads and inspects CSV/Excel files
2. **📊 Data Analysis Agent** - Statistical analysis, outlier detection, correlations
3. **📈 Visualization Agent** - Creates charts (heatmap, bar, histogram, boxplot)
4. **💡 Insights Generator Agent** - Generates narrative insights and recommendations
5. **📤 Export Agent** - Exports comprehensive analysis reports

### 🎯 **1 Orchestrator Agent**
- Coordinates all 5 specialist agents
- Manages workflow and delegation
- Ensures comprehensive analysis

### 🎨 **Interactive UI**
- File upload widget (CSV/Excel support)
- One-click analysis button
- Real-time progress updates
- Beautiful visualizations

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR AGENT                        │
│              (Coordinates all specialists)                   │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┬──────────────┬──────┐
        │               │               │              │      │
┌───────▼──────┐ ┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼─────┐ │
│ File Reader  │ │ Data        │ │Visualiza- │ │ Insights  │ │
│   Agent      │ │ Analyzer    │ │tion Agent │ │ Generator │ │
│              │ │   Agent     │ │           │ │   Agent   │ │
└──────────────┘ └─────────────┘ └───────────┘ └───────────┘ │
                                                               │
                                                    ┌──────────▼────┐
                                                    │ Export Agent  │
                                                    └───────────────┘
```

## 🚀 Quick Start

### Prerequisites

1. **Kaggle Account** with verified phone number
2. **Google AI Studio API Key**
   - Get it here: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)

### Setup Instructions

#### Step 1: Add API Key to Kaggle Secrets

1. Go to your Kaggle account settings
2. Navigate to **Secrets** section
3. Add new secret:
   - **Label**: `GOOGLE_API_KEY`
   - **Value**: Your Gemini API key
4. Attach the secret to your notebook

#### Step 2: Run the Notebook

1. Copy the complete notebook code
2. Create a new Kaggle notebook
3. Paste the code and click **"Copy & Edit"**
4. Run all cells in order (do NOT use "Run All" - run one by one)
5. Wait for the UI to appear at the bottom

#### Step 3: Upload & Analyze

1. Click the **"📁 Upload"** button
2. Select your CSV or Excel file
3. Click **"🚀 Analyze"** button
4. Watch the multi-agent system work!

## 📊 What You'll Get

### 1. File Metadata
- Row and column count
- Data types
- Missing values summary
- Sample data preview

### 2. Statistical Analysis
- Descriptive statistics (mean, std, min, max, quartiles)
- Correlation matrix
- Outlier detection (IQR method)
- Duplicate detection

### 3. Visualizations
- **Correlation Heatmap** - Shows relationships between numeric variables
- **Bar Charts** - Displays categorical data distribution
- **Histograms** - Shows data distributions
- **Box Plots** - Identifies outliers visually

### 4. Insights & Recommendations
- Key findings in plain language
- Data quality issues
- Actionable recommendations
- Summary statistics

### 5. Export
- JSON report with all analysis results
- Visualization file paths
- Complete audit trail

## 🛠️ Technical Details

### Technology Stack
- **Framework**: Google Agent Development Kit (ADK)
- **Model**: Gemini 2.5 Flash Lite
- **UI**: Jupyter Widgets (ipywidgets)
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn

### Agent Communication
- Orchestrator uses **sub-agent delegation**
- Shared storage for inter-agent data exchange
- Asynchronous execution for efficiency

### Tools Per Agent

**File Reader Agent** (3 tools):
- `read_csv_tool`
- `read_excel_tool`
- `list_loaded_files`

**Data Analysis Agent** (3 tools):
- `statistical_analysis_tool`
- `detect_outliers_tool`
- `correlation_analysis_tool`

**Visualization Agent** (4 tools):
- `create_correlation_heatmap_tool`
- `create_bar_chart_tool`
- `create_distribution_histogram_tool`
- `create_box_plot_tool`

**Insights Generator Agent** (2 tools):
- `generate_narrative_insights_tool`
- `generate_summary_report_tool`

**Export Agent** (1 tool):
- `export_analysis_report_tool`

## 📁 File Structure

```
multi-agent-system/
│
├── Complete Notebook (All in one)
│   ├── Cell 1: Environment Setup
│   ├── Cell 2: API Configuration
│   ├── Cell 3-7: Agent Tools (15 tools total)
│   ├── Cell 8: Create 5 Specialized Agents
│   ├── Cell 9: Create Orchestrator Agent
│   ├── Cell 10: File Upload UI Logic
│   └── Cell 11: Display UI
│
└── Output Files (Generated)
    ├── {filename}_heatmap.png
    ├── {filename}_bar_*.png
    ├── {filename}_histogram.png
    ├── {filename}_boxplot.png
    └── {filename}_report.json
```

## 🎯 Use Cases

### Business Analytics
- Sales data analysis
- Customer behavior insights
- Performance metrics evaluation

### Data Science
- Exploratory Data Analysis (EDA)
- Feature correlation discovery
- Outlier detection

### Quality Assurance
- Data quality assessment
- Missing value detection
- Duplicate identification

### Reporting
- Automated insight generation
- Executive summaries
- Data storytelling

## 🔧 Customization

### Add New Agent

```python
custom_agent = LlmAgent(
    model=Gemini(model=MODEL_NAME, retry_options=retry_config),
    name="custom_agent",
    description="Your agent description",
    instruction="Your detailed instructions",
    tools=[your_tool_1, your_tool_2]
)

# Add to orchestrator
orchestrator_agent = LlmAgent(
    ...
    sub_agents=[..., custom_agent]
)
```

### Add New Tool

```python
def custom_tool(filename: str, param: str) -> Dict[str, Any]:
    """Your tool description."""
    try:
        # Your logic here
        return {"status": "success", "result": "your_result"}
    except Exception as e:
        return {"status": "error", "message": str(e)}
```

### Add New Visualization

```python
def create_custom_chart_tool(filename: str) -> Dict[str, Any]:
    """Create custom visualization."""
    try:
        df = SHARED_STORAGE["dataframes"][filename]
        
        # Your plotting code
        plt.figure(figsize=(10, 6))
        # ... your chart ...
        
        chart_path = f"{filename}_custom.png"
        plt.savefig(chart_path, dpi=150)
        plt.show()
        plt.close()
        
        return {"status": "success", "chart_path": chart_path}
    except Exception as e:
        return {"status": "error", "message": str(e)}
```

## ⚠️ Important Notes

### Rate Limits
- **Avoid "Run All"** - Run cells one by one to avoid API rate limits
- If you get 429 errors, wait a few minutes and retry
- Each analysis makes multiple API calls (5-10 typically)

### File Size Limits
- **Kaggle**: Max 20 MB per file
- **Memory**: Large files may require more RAM
- **Recommendation**: Test with small files first

### Supported File Formats
- ✅ CSV (.csv)
- ✅ Excel (.xlsx, .xls)
- ❌ JSON, XML, SQL (not currently supported)

## 🐛 Troubleshooting

### "API Key Not Found"
**Solution**: Add `GOOGLE_API_KEY` to Kaggle Secrets (see Setup)

### "File Not Loaded" Error
**Solution**: 
- Check file format (CSV/Excel only)
- Verify file uploaded successfully
- Look for green "✅ Uploaded" message

### Visualizations Not Appearing
**Solution**:
- Check if data has numeric columns (for heatmap)
- Check if data has categorical columns (for bar chart)
- Review error messages in output

### Agent Not Responding
**Solution**:
- Wait 30-60 seconds (API may be slow)
- Check API key validity
- Restart notebook and try again

## 📚 Learn More

### Google ADK Documentation
- [ADK Overview](https://google.github.io/adk-docs/)
- [Agent Creation](https://google.github.io/adk-docs/agents/)
- [Tools](https://google.github.io/adk-docs/tools/)
- [Sessions](https://google.github.io/adk-docs/sessions/)

### Kaggle Resources
- [Kaggle 5-Day AI Course](https://www.kaggle.com/learn-guide/5-day-genai)
- [Kaggle Notebooks](https://www.kaggle.com/docs/notebooks)

## 🤝 Contributing

Want to improve this system? Here are ideas:

1. **Add more agents** (e.g., Prediction Agent, Anomaly Detection Agent)
2. **Support more file formats** (JSON, Parquet, SQL)
3. **Add more visualizations** (scatter plots, time series, etc.)
4. **Implement caching** for faster repeated analyses
5. **Add unit tests** for tools and agents

## 📝 License

This project is created for educational purposes as part of the Kaggle 5-Day AI Agents course.

## 🙏 Acknowledgments

- **Google AI** for the Agent Development Kit (ADK)
- **Kaggle** for the 5-Day Agents course
- **Gemini API** for powering the agents

## 📞 Support

- **Kaggle Discord**: [https://discord.com/invite/kaggle](https://discord.com/invite/kaggle)
- **ADK GitHub**: [https://github.com/google/adk](https://github.com/google/adk)

---

## 🎓 Example Output

```
🤖 MULTI-AGENT ANALYSIS STARTED
================================================================================

📁 File: sample_data.csv

📊 Orchestrator coordinating agents...

📋 FILE INFORMATION (file_reader_agent):
   • Filename: sample_data
   • Rows: 1,000
   • Columns: 8
   • Numeric columns: 5
   • Categorical columns: 3

📈 STATISTICAL ANALYSIS (data_analysis_agent):
   • Mean revenue: $45,230
   • Standard deviation: $12,450
   • Found 23 outliers in 'price' column
   • High correlation between 'quantity' and 'revenue' (0.89)

💡 KEY INSIGHTS (insights_generator_agent):
   ✓ Dataset contains 1,000 rows and 8 columns
   ✓ 5 numeric columns available for quantitative analysis
   ⚠️ High missing values in: address (15%)
   ⚠️ Found 12 duplicate rows (1.2%)

📊 VISUALIZATIONS CREATED (visualization_agent):
   1. Correlation Heatmap: sample_data_heatmap.png
   2. Bar Chart: sample_data_bar_category.png
   3. Distribution Histogram: sample_data_histogram.png
   4. Box Plot: sample_data_boxplot.png

🎯 RECOMMENDATIONS:
   • Consider imputation for high missing values
   • Review and remove duplicate records
   • Investigate outliers in 'price' column

✅ ANALYSIS COMPLETE
================================================================================
```

---

**Built with ❤️ using Google ADK | Powered by Gemini 2.5 Flash Lite**

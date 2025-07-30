## Overview

ElectionWatch is a multi-agent system designed for the ElectionWatch platform. It uses the Google Agent Development Kit (ADK) to orchestrate various specialized agents for tasks related to misinformation tracking, actor identification, trend analysis, and lexicon management.

**Base URL**: `http://localhost:8080` (local development)  
**Production URL**: `https://electionwatch-agents-api-97682702333.europe-west1.run.app`

## 🎯 Main Analysis Endpoint

**`POST /run_analysis`** is the **primary and recommended endpoint** for all analysis requests. The legacy `/AnalysePosts` endpoint is deprecated but maintained for backward compatibility.

## 🚀 Quick Start

### Health Check
```bash
curl http://localhost:8080/health
```

### Quick Analysis Example
```bash
curl -X POST "http://localhost:8080/run_analysis" \
  -H "Content-Type: application/json" \
  -d '{
    "analysis_type": "misinformation_detection",
    "text_content": "Sample content to analyze for misinformation...",
    "priority": "medium",
    "metadata": {
      "content_type": "text_post",
      "region": "nigeria",
      "language": "en"
    }
  }'
```
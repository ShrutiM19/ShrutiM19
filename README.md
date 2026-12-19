<p align="center">
  <img src="assets/renaissance-dreamscape.jpg" width="100%" alt="A Renaissance-inspired woman unfurls a manuscript into a modern spreadsheet, where classical scholars and contemporary analysts discover patterns in data. Original conceptual artwork.">
</p>

# Shruti M

**Data & AI Analyst** · Analytics, data products and applied AI

I turn complex data into products and decisions people can use. My work spans digital media, marketing, litigation finance, robotics and financial analytics.

<p align="center"><a href="#explore-the-gallery">Enter the gallery</a> · <a href="#selected-work">Explore projects</a> · <a href="#technical-toolkit">Technical toolkit</a> · <a href="#research--experimentation">Research archive</a> · <a href="https://nr6-fleet-os.streamlit.app">Try a live demo</a></p>

## Explore the gallery

<p align="center">
  <a href="#selected-work"><img src="assets/renaissance/analytical-journey.svg" width="100%" alt="A small animated robot moves between four Renaissance-inspired exhibits: observe, understand, experiment and decide. Select to explore the project gallery."></a>
</p>

### The analyst's challenge

Two decisions from the projects below. Choose an answer to reveal the reasoning, then inspect the evidence.

<table width="100%">
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <h3>01 · The growth decision</h3>
        <sub>Marksignal · Marketing analytics</sub>
        <p>Email generated £9,240 of attributed revenue on £1,200 spend in the bundled sample. What should we do next?</p>
        <details>
          <summary>Increase the budget immediately.</summary>
          <p><b>Not yet.</b> The 7.7× sample ROAS is promising, but it does not establish incremental revenue, contribution margin, or whether the channel can scale.</p>
        </details>
        <details>
          <summary>Test incremental profit from more spend.</summary>
          <p><b>Better decision.</b> Test a targeted increase against a holdout, define a margin-based success metric and check whether the extra spend creates additional profit.</p>
        </details>
        <p><a href="https://github.com/ShrutiM19/marksignal/blob/main/marksignal.jsx">Inspect the metric calculations →</a></p>
      </td>
      <td width="50%" valign="top">
        <h3>02 · The robotics decision</h3>
        <sub>NR6 Fleet OS · Predictive maintenance</sub>
        <p>Adding motor temperature to a fault model improved held-out AUC from 0.71 to 0.82 on simulated telemetry. Would you deploy it to a real fleet?</p>
        <details>
          <summary>Deploy now; the AUC improved.</summary>
          <p><b>Not yet.</b> Simulated results cannot establish real-world performance, and AUC alone does not tell us how many false alarms operators would receive.</p>
        </details>
        <details>
          <summary>Validate real telemetry and alert costs first.</summary>
          <p><b>Better decision.</b> Run a monitored trial, evaluate real fault labels, calibration and the precision/recall trade-off at operational thresholds before deploying.</p>
        </details>
        <p><a href="https://github.com/ShrutiM19/nr6-fleet-os/blob/main/docs/images/chart_auc.png">Inspect the model comparison →</a></p>
      </td>
    </tr>
  </tbody>
</table>

## Selected work

Choose a question below to uncover the approach, result and code.

<table width="100%">
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/nr6-fleet-os"><img src="assets/spreadsheet-projects/nr6-robot-fleet.jpg" width="100%" alt="A miniature mixed fleet of humanoid, cleaning, delivery and mobile robots explores spreadsheet warehouse lanes."></a>
        <h3><a href="https://github.com/ShrutiM19/nr6-fleet-os">NR6 Fleet OS</a></h3>
        <sub>Robotics · Applied machine learning</sub>
        <p>Fleet telemetry, anomaly detection, fault prediction and unit economics using simulated robot data.</p>
        <a href="https://nr6-fleet-os.streamlit.app">Live application ↗</a>
        <details>
          <summary><b>What makes a robot fault predictable?</b></summary>
          <p>On held-out simulated data, adding motor temperature to brand and fault history improved the fault model's AUC from <b>0.71 to 0.82</b>. The project also tests a separate anomaly detector for unfamiliar faults.</p>
          <p><a href="https://github.com/ShrutiM19/nr6-fleet-os/blob/main/docs/images/chart_auc.png">See the model comparison</a> · <a href="https://github.com/ShrutiM19/nr6-fleet-os/blob/main/docs/images/architecture.png">Architecture</a> · <a href="https://github.com/ShrutiM19/nr6-fleet-os/blob/main/src/nr6/health_model.py">Prediction code</a> · <a href="https://github.com/ShrutiM19/nr6-fleet-os/blob/main/tests/test_adapters.py">Automated tests</a></p>
        </details>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/verdictiq"><img src="assets/spreadsheet-projects/verdictiq-lady-justice.jpg" width="100%" alt="Blindfolded Lady Justice holds golden scales beside sealed case files and a lockable glass document compartment on a risk assessment spreadsheet."></a>
        <h3><a href="https://github.com/ShrutiM19/verdictiq">VerdictIQ</a></h3>
        <sub>LegalTech · On-device AI</sub>
        <p>Privacy-first litigation finance case screening and risk scoring designed for local processing.</p>
        <details>
          <summary><b>Can a confidential case PDF be analysed locally?</b></summary>
          <p>The prototype extracts PDF text and sends it to Mistral via a local Ollama instance, then parses a structured risk score and draft screening recommendation. Results require human review; this is not an audited production system.</p>
          <p><a href="https://github.com/ShrutiM19/verdictiq/blob/main/app.py">See the screening logic</a> · <a href="https://github.com/ShrutiM19/verdictiq/blob/main/README.md#how-to-run">Run the prototype locally</a></p>
        </details>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/prism"><img src="assets/spreadsheet-projects/prism.jpg" width="100%" alt="Newspaper source cards pass through a glass prism and emerge in structured spreadsheet cells."></a>
        <h3><a href="https://github.com/ShrutiM19/prism">Prism</a></h3>
        <sub>Financial intelligence · RAG</sub>
        <p>Retrieval-augmented research and live news analysis producing structured financial intelligence briefs.</p>
        <details>
          <summary><b>How do you combine annual reports and live news?</b></summary>
          <p>Prism retrieves relevant excerpts from a ChromaDB document index and combines them with a news-retrieval agent. The generated brief separates summary, insights, live signals and source notes; individual claims still need checking.</p>
          <p><a href="https://github.com/ShrutiM19/prism/blob/main/briefs/brief_2026_03_27.md">Read a sample generated brief</a> · <a href="https://github.com/ShrutiM19/prism/blob/main/src/rag.py">Retrieval pipeline</a> · <a href="https://github.com/ShrutiM19/prism/blob/main/src/ingest.py">Document ingestion</a></p>
        </details>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/fintech-analytics-platform"><img src="assets/spreadsheet-projects/fintech.jpg" width="100%" alt="Raw data blocks move through a miniature processing line into organized spreadsheet tables."></a>
        <h3><a href="https://github.com/ShrutiM19/fintech-analytics-platform">Fintech Analytics Platform</a></h3>
        <sub>Analytics engineering · dbt · DuckDB</sub>
        <p>Tested data models and reporting built on a pipeline of 50,000 synthetic bank transactions.</p>
        <details>
          <summary><b>How do 50,000 transactions become useful insights?</b></summary>
          <p>The synthetic dataset moves through staging, intermediate and reporting models, with <b>39 dbt data tests defined</b> in the project documentation. SQL window functions calculate month-on-month changes and cumulative totals.</p>
          <p><a href="https://github.com/ShrutiM19/fintech-analytics-platform/blob/main/fintech_analytics/models/marts/mart_monthly_trends.sql">Inspect the monthly SQL model</a> · <a href="https://github.com/ShrutiM19/fintech-analytics-platform/blob/main/fintech_analytics/models/staging/schema.yml">Data quality tests</a> · <a href="https://github.com/ShrutiM19/fintech-analytics-platform/blob/main/dashboard/app.py">Dashboard code</a></p>
        </details>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/marksignal"><img src="assets/spreadsheet-projects/marksignal.jpg" width="100%" alt="A miniature audience moves through a sculptural spreadsheet conversion funnel."></a>
        <h3><a href="https://github.com/ShrutiM19/marksignal">Marksignal</a></h3>
        <sub>Marketing analytics · Decision intelligence</sub>
        <p>Campaign performance dashboard with AI-assisted analysis and recommendations.</p>
        <details>
          <summary><b>Which channel has the best sample ROAS?</b></summary>
          <p>In the bundled example, email returns <b>7.7×</b> revenue on ad spend (£9,240 / £1,200), ahead of Google Ads and Meta. The dashboard calculates ROAS, CTR, CPA and CPC from a campaign CSV before the AI narrative layer.</p>
          <p><a href="https://github.com/ShrutiM19/marksignal/blob/main/marksignal.jsx">Inspect the metric calculations</a></p>
        </details>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/ShrutiM19/renewable-energy-sentiment"><img src="assets/spreadsheet-projects/energy.jpg" width="100%" alt="Spreadsheet cells transition into a miniature landscape of wind turbines and solar arrays alongside research documents."></a>
        <h3><a href="https://github.com/ShrutiM19/renewable-energy-sentiment">Renewable Energy Sentiment</a></h3>
        <sub>Energy research · Natural language processing</sub>
        <p>Sentiment analysis and investment signal scoring across 392 renewable energy articles.</p>
        <details>
          <summary><b>Does more news coverage mean a stronger signal?</b></summary>
          <p>Not in this 28-day sample. Solar had the highest coverage (92 articles), but investment news had the highest composite signal (65.7/100). The prototype uses VADER and researcher-defined weights; the score is not validated against actual investment flows.</p>
          <p><a href="https://github.com/ShrutiM19/renewable-energy-sentiment/blob/main/chart_investment_signal.png">See the signal comparison chart</a> · <a href="https://github.com/ShrutiM19/renewable-energy-sentiment/blob/main/analyse_sentiment.py">Inspect the scoring method</a> · <a href="https://github.com/ShrutiM19/renewable-energy-sentiment/blob/main/renewable_news_scored.csv">Explore the scored data</a></p>
        </details>
      </td>
    </tr>
  </tbody>
</table>

## Technical toolkit

<img src="assets/renaissance/toolkit-clouds.jpg" width="100%" alt="A monumental keyboard emerging from pale blue clouds, inhabited by miniature Renaissance scholars and modern analysts.">

| Discipline | Tools |
|:---|:---|
| **Analytics & experimentation** | SQL · Python · Excel · Power BI · Tableau · GA4 · A/B testing |
| **Data engineering** | dbt · DuckDB · PostgreSQL · BigQuery · Snowflake |
| **Applied AI** | RAG · Claude · ChromaDB · Ollama · scikit-learn |
| **Prototyping & delivery** | Streamlit · Jupyter · Git |

## Research & experimentation

<img src="assets/renaissance/archive-clouds.jpg" width="100%" alt="A luminous Renaissance gallery of framed art and analytical data exhibits, open to blue sky and clouds.">

**Customer & growth analytics** — [Fintech customer analysis](https://github.com/ShrutiM19/Fintech-customer-analysis) · [Neoflow acquisition analytics](https://github.com/ShrutiM19/neoflow-acquisition-analytics)

**Product & media** — [SaaS A/B testing](https://github.com/ShrutiM19/saas-ab-testing) · [Media subscription analysis](https://github.com/ShrutiM19/media-subscription-analysis) · [Guardian content dashboard](https://github.com/ShrutiM19/guardian-content-dashboard) · [Spotify analytics](https://github.com/ShrutiM19/spotify-analytics-2026)

**Financial intelligence** — [AI financial news analyst](https://github.com/ShrutiM19/ai-financial-news-analyst) · [Fintech Pulse](https://github.com/ShrutiM19/fintech-pulse) · [International debt analysis](https://github.com/ShrutiM19/International-debt-analysis)

---

<sub>15 projects · Conceptual artwork is illustrative; project data is synthetic or simulated where noted.</sub>

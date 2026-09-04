# **Ashish Kumar Singh**                                                                            
<!-- <code>I believe in crafting elegant solutions that make a difference, whether I'm building web applications, exploring AI, or embarking on my path to conquer the goals as a <code> **Insight Explorer** </code>.</code> -->
<code> **Data Engineer** </code> - building with SQL, Python, and BI tools, and applying that same engineering discipline to RAG/LLM systems (retrieval evaluation, observability, pipelines).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashish-kumar-singh-440146227/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashishk.singh1008@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-informational?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./Ashish_Kumar_Singh_Resume.pdf)

---

## About

I work with data end to end - pulling and modeling it is SQL, analyzing it in Python, and turning it into dashboards in Power BI. Recently I've been applying that same approach to RAG and LLM systems: not just calling an API, but measuring retrieval quality, tracking latency and token cost, and building the pipelines that make an LLM application observable and reliable.

## Featured Projects
 
### 🔍 DataTalksClub Books Assistant
RAG application over a 1,979-document corpus, with retrieval strategies benchmarked head-to-head
against 1,881 ground-truth questions.
- Compared Text Search, TF-IDF, and Semantic Search (Sentence Transformer embeddings) — Text Search led at **99.95% Hit@5 / 99.73% MRR**
- Modular pipeline: ingestion → retrieval → prompt construction → LLM generation → evaluation → monitoring
- Llama 3.3 70B via Groq, with a Streamlit dashboard tracking token usage, latency, and user feedback
- Fully containerized with Docker for reproducible deployment

**Stack:** Python · RAG · Groq · Sentence Transformers · dlt · DuckDB · Docker · Streamlit 
[[Link](https://github.com/aksingh-08/DataTalksClub_Books_Assistant)]
 
### 📊 End-to-End RAG & LLM Observability Platform
Instrumented a RAG pipeline with distributed tracing to answer a question most RAG demos never ask:
*where does the time and cost actually go?*
- OpenTelemetry spans across `rag`, `search`, and `llm` stages — found LLM inference dominates latency (~12.9s vs ~4.5ms for search)
- Retrieval evaluated with Hit Rate/MRR; answer quality scored via cosine similarity and LLM-as-a-Judge
- Built a SQLite span exporter and a dlt → DuckDB pipeline to query trace data with SQL
- Added Pydantic AI + Logfire for agent-level observability (per-execution span tracking)

**Stack:** Python · OpenAI/GitHub Models · PostgreSQL · Grafana · OpenTelemetry · Logfire · dlt · DuckDB
[[Link](https://github.com/aksingh-08/llm_zoomCAMP_2026)]
 
> More projects in my [pinned repositories](https://github.com/aksingh-08?tab=repositories).

## Skills
 
- **Languages & Querying:** Python · SQL
- **Data Engineering:** dlt · DuckDB · PostgreSQL · SQLite · Docker
- **BI & Visualization:** Power BI · Microsoft Fabric · Streamlit · Grafana
- **AI / LLM:** RAG · Vector Search · LLM Evaluation · OpenTelemetry · Logfire · Pydantic AI
- **Tools:** Git · GitHub · Jupyter · NumPy · Pandas
 
## Certifications
 
- [Microsoft Certified: Fabric Analytics Engineer Associate](https://learn.microsoft.com/api/credentials/share/en-us/18936860/5E9AD34D578BDD10?sharingId=2A4262C729404996)
- [Microsoft Certified: Power BI Data Analyst Associate](https://learn.microsoft.com/api/credentials/share/en-us/18936860/5E9AD34D578BDD10?sharingId=2A4262C729404996)

## Education
 
- **Master of Computer Applications** — ITS Mohan Nagar, Ghaziabad Affiliated to Dr. A.P.J. Abdul Kalam Technical University, Lucknow | 2025 - 27
- **Bachelor of Computer Applications** — DIT University, Dehradun | 2021 - 2024

<!--### 💻 Craftsmanship Arsenal:
<!-- ![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) 
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white) 
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) 
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) 
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) 
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) 
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) 
![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white) 
![HackerRank](https://img.shields.io/badge/-Hackerrank-2EC866?style=for-the-badge&logo=HackerRank&logoColor=white) 
![Apple](https://img.shields.io/badge/Apple-%23000000.svg?style=for-the-badge&logo=apple&logoColor=white) 
![Motorola](https://img.shields.io/badge/Motorola-%23E1140A.svg?style=for-the-badge&logo=motorola&logoColor=white) 
![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white) 
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white) 
![Google Meet](https://img.shields.io/badge/Google%20Meet-00897B?style=for-the-badge&logo=google-meet&logoColor=white) 
![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white) 
![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white) 
![Linktree](https://img.shields.io/badge/linktree-1de9b6?style=for-the-badge&logo=linktree&logoColor=white) 
![Pinterest](https://img.shields.io/badge/Pinterest-%23E60023.svg?style=for-the-badge&logo=Pinterest&logoColor=white) 
![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white) 
![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white) 
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white) 
![X](https://img.shields.io/badge/X-%23000000.svg?style=for-the-badge&logo=X&logoColor=white) 
![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white) 
![Zoom](https://img.shields.io/badge/Zoom-2D8CFF?style=for-the-badge&logo=zoom&logoColor=white) 
![Google](https://img.shields.io/badge/google-4285F4?style=for-the-badge&logo=google&logoColor=white) 
![Microsoft Word](https://img.shields.io/badge/Microsoft_Word-2B579A?style=for-the-badge&logo=microsoft-word&logoColor=white) 
![Microsoft PowerPoint](https://img.shields.io/badge/Microsoft_PowerPoint-B7472A?style=for-the-badge&logo=microsoft-powerpoint&logoColor=white) 
![Microsoft Office](https://img.shields.io/badge/Microsoft_Office-D83B01?style=for-the-badge&logo=microsoft-office&logoColor=white) 
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white) 
![Microsoft](https://img.shields.io/badge/Microsoft-0078D4?style=for-the-badge&logo=microsoft&logoColor=white) 
![Spotify](https://img.shields.io/badge/Spotify-1ED760?style=for-the-badge&logo=spotify&logoColor=white) 
![Apple Music](https://img.shields.io/badge/Apple_Music-9933CC?style=for-the-badge&logo=apple-music&logoColor=white) 
![Windows Terminal](https://img.shields.io/badge/Windows%20Terminal-%234D4D4D.svg?style=for-the-badge&logo=windows-terminal&logoColor=white) 
![Steam](https://img.shields.io/badge/steam-%23000000.svg?style=for-the-badge&logo=steam&logoColor=white) 
![Epic Games](https://img.shields.io/badge/epicgames-%23313131.svg?style=for-the-badge&logo=epicgames&logoColor=white) 
![AMD](https://img.shields.io/badge/AMD-%23000000.svg?style=for-the-badge&logo=amd&logoColor=white) 
![Phonepe](https://img.shields.io/badge/Phonepe-54039A?style=for-the-badge&logo=phonepe&logoColor=white) 
![Paytm](https://img.shields.io/badge/Paytm-1C2C94?style=for-the-badge&logo=paytm&logoColor=05BAF3) 
![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white) 
![Google Pay](https://img.shields.io/badge/GooglePay-%233780F1.svg?style=for-the-badge&logo=Google-Pay&logoColor=white) 
![Apple Pay](https://img.shields.io/badge/ApplePay-000000.svg?style=for-the-badge&logo=Apple-Pay&logoColor=white) 
![Amazon Pay](https://img.shields.io/badge/AmazonPay-ff9900.svg?style=for-the-badge&logo=Amazon-Pay&logoColor=white) 
![Udemy](https://img.shields.io/badge/Udemy-A435F0?style=for-the-badge&logo=Udemy&logoColor=white) 
![Microsoft Learn](https://img.shields.io/badge/Microsoft_Learn-258ffa?style=for-the-badge&logo=microsoft&logoColor=white) 
![GeeksForGeeks](https://img.shields.io/badge/GeeksforGeeks-gray?style=for-the-badge&logo=geeksforgeeks&logoColor=35914c) 
![Datacamp](https://img.shields.io/badge/Datacamp-05192D?style=for-the-badge&logo=datacamp&logoColor=03E860) 
![Coursera](https://img.shields.io/badge/Coursera-%230056D2.svg?style=for-the-badge&logo=Coursera&logoColor=white) 
![Wikipedia](https://img.shields.io/badge/Wikipedia-%23000000.svg?style=for-the-badge&logo=wikipedia&logoColor=white) 
![Quora](https://img.shields.io/badge/Quora-%23B92B27.svg?style=for-the-badge&logo=Quora&logoColor=white) 
![Kaggle](https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge&logo=kaggle&logoColor=white) 
![LeetCode](https://img.shields.io/badge/LeetCode-000000?style=for-the-badge&logo=LeetCode&logoColor=#d16c06) 
![Stack Overflow](https://img.shields.io/badge/-Stackoverflow-FE7A16?style=for-the-badge&logo=stack-overflow&logoColor=white) 
![Hackerrank](https://img.shields.io/badge/-Hackerrank-2EC866?style=for-the-badge&logo=HackerRank&logoColor=white) 
![CodePen](https://img.shields.io/badge/Codepen-000000?style=for-the-badge&logo=codepen&logoColor=white) 
![Adobe Acrobat Reader](https://img.shields.io/badge/Adobe%20Acrobat%20Reader-EC1C24.svg?style=for-the-badge&logo=Adobe%20Acrobat%20Reader&logoColor=white) 
![OneDrive](https://img.shields.io/badge/OneDrive-0078D4.svg?style=for-the-badge&logo=microsoftonedrive&logoColor=white) 
![OneDrive](https://img.shields.io/badge/OneDrive-white?style=for-the-badge&logo=Microsoft%20OneDrive&logoColor=0078D4) 
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white) 
![Google Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?style=for-the-badge&logo=GoogleChrome&logoColor=white) 
![Edge](https://img.shields.io/badge/Edge-0078D7?style=for-the-badge&logo=Microsoft-edge&logoColor=white) 
![Brave](https://img.shields.io/badge/Brave-FB542B?style=for-the-badge&logo=Brave&logoColor=white) 
![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white) 
![Google Gemini](https://img.shields.io/badge/google%20gemini-8E75B2?style=for-the-badge&logo=google%20gemini&logoColor=white) 
[![v0](https://img.shields.io/badge/v0-000?logo=v0&logoColor=fff)](#) 
[![Arc](https://img.shields.io/badge/Arc-FCBFBD?logo=arc&logoColor=000)](#) 
[![Unsplash](https://img.shields.io/badge/Unsplash-000000?logo=Unsplash&logoColor=white)](#) -->


<!--![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) 
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) 
![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white) 
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white) 

<!-- ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) -->

<!--![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) 
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) 
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white) 
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white) 
![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) 

![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) 
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) 
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) 
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) 

<!-- ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) 
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=%white) 
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) 
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white) 
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) 
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white) 
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=plotly&logoColor=white) -->

<!--![ChatGPT](https://img.shields.io/badge/chatGPT-74aa9c?style=for-the-badge&logo=openai&logoColor=white) 
[![Claude](https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=fff)](#) 

### Microsoft Certification
- [Microsoft Certified: Power BI Data Analyst Associate](https://learn.microsoft.com/en-us/users/18936860/credentials/ae1ebc2d679ddfd7?ref=https%3A%2F%2Fwww.linkedin.com%2F)


<!--- ### Microsoft Learn Achievements
- [Create and use analytics reports with Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/9X9JEQMU?sharingId=2A4262C729404996)
* [Model data with Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/UYUTENA3?sharingId=2A4262C729404996)
- [Build Power BI visuals and reports](https://learn.microsoft.com/api/achievements/share/en-us/18936860/N2HYTBQF?sharingId=2A4262C729404996)
- [Design effective reports in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/9XG3TQCU?sharingId=2A4262C729404996)
- [Manage workspaces and datasets in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/HACC4JS8?sharingId=2A4262C729404996)
- [Get started with Microsoft data analytics](https://learn.microsoft.com/api/achievements/share/en-us/18936860/N7TADV2F?sharingId=2A4262C729404996)
- [Get and transform data with Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/24UTBP2V?sharingId=2A4262C729404996)
- [Prepare data for analysis with Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/DGR3CLBJ?sharingId=2A4262C729404996)

- [Publish and share in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/FVFCTJBX?sharingId=2A4262C729404996)
- [Explore data in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/FVFCTQVX?sharingId=2A4262C729404996)
- [Use visuals in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/ESER8K9P?sharingId=2A4262C729404996)
- [Model data in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/9X9JQJJU?sharingId=2A4262C729404996)
- [Optimize a model for performance in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/3R3SPFAH?sharingId=2A4262C729404996)
- [Use DAX time intelligence functions in Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/UYUDUBR3?sharingId=2A4262C729404996)
- [Modify DAX filter context in Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/HA3UCRQ8?sharingId=2A4262C729404996)
- [Add calculated tables and columns to Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/FV8PZH8X?sharingId=2A4262C729404996)
- [Add measures to Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/KGE9FZ4B?sharingId=2A4262C729404996)
- [Write DAX formulas for Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/N2HQKMDF?sharingId=2A4262C729404996)
- [Design a semantic model in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/FV8E4BVX?sharingId=2A4262C729404996)
- [Perform analytics in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/WZ3XJKQN?sharingId=2A4262C729404996)
- [Enhance Power BI report designs for the user experience](https://learn.microsoft.com/api/achievements/share/en-us/18936860/87UNGK3W?sharingId=2A4262C729404996)
- [Configure Power BI report filters](https://learn.microsoft.com/api/achievements/share/en-us/18936860/B6PJ3GTD?sharingId=2A4262C729404996)
- [Create visual calculations in Power BI Desktop](https://learn.microsoft.com/api/achievements/share/en-us/18936860/YQNAP5WR?sharingId=2A4262C729404996)
- [Design Power BI reports](https://learn.microsoft.com/api/achievements/share/en-us/18936860/74X7TXQZ?sharingId=2A4262C729404996)
- [Scope report design requirements](https://learn.microsoft.com/api/achievements/share/en-us/18936860/DCPBEF5J?sharingId=2A4262C729404996)
- [Implement row-level security](https://learn.microsoft.com/api/achievements/share/en-us/18936860/FVHHJLCX?sharingId=2A4262C729404996)
- [Create dashboards in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/WZU9WLYN?sharingId=2A4262C729404996)
- [Manage semantic models in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/DCPE2VHJ?sharingId=2A4262C729404996)
- [Create and manage workspaces in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/879YZBGW?sharingId=2A4262C729404996)
- [Create interactive reports using Copilot for Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/9XJB339U?sharingId=2A4262C729404996)
- [Explore core data concepts](https://learn.microsoft.com/api/achievements/share/en-us/18936860/D636F85J?sharingId=2A4262C729404996)
- [Describe Power BI Desktop models](https://learn.microsoft.com/api/achievements/share/en-us/18936860/2KQMEETV?sharingId=2A4262C729404996)
- [Clean, transform, and load data in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/K5X9GSPB?sharingId=2A4262C729404996)
- [Get data in Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/CWEXDCM9?sharingId=2A4262C729404996)
- [Get started with Power Automate](https://learn.microsoft.com/api/achievements/share/en-us/18936860/3XKX7KEH?sharingId=2A4262C729404996)
- [Get data with Power BI Desktop](https://learn.microsoft.com/api/achievements/share/en-us/18936860/4SFSBTJK?sharingId=2A4262C729404996)
- [Get started building with Power BI](https://learn.microsoft.com/api/achievements/share/en-us/18936860/QD8B3SJE?sharingId=2A4262C729404996)
- [Discover data analysis](https://learn.microsoft.com/api/achievements/share/en-us/18936860/7ECQM6LZ?sharingId=2A4262C729404996) --->

<!-- ### Holopin's
[![An image of @akscoder082003's Holopin badges, which is a link to view their full Holopin profile](https://holopin.me/akscoder082003)](https://holopin.io/@akscoder082003)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical) -->


<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/213866269-5d00981c-7c98-46d7-8a8e-16f462f15227.gif" width="250" />
  <img src="https://user-images.githubusercontent.com/74038190/213866269-5d00981c-7c98-46d7-8a8e-16f462f15227.gif" width="250" />
  <img src="https://user-images.githubusercontent.com/74038190/213866269-5d00981c-7c98-46d7-8a8e-16f462f15227.gif" width="250" />
</div>


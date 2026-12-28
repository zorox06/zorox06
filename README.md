<img width="100%" src="./assets/hyderabad.svg" alt="Akshay Sekhar B · Hyderabad, India · Applied ML, AI agents and open source" />

<p align="center">
  <a href="https://www.linkedin.com/in/akshaysekharb"><strong>LinkedIn</strong></a> &nbsp; ✦ &nbsp;
  <a href="https://pypi.org/project/spliv/"><strong>PyPI</strong></a> &nbsp; ✦ &nbsp;
  <a href="https://github.com/zorox06?tab=repositories"><strong>Repositories</strong></a>
</p>

**Hey, I’m Akshay.** I study Computer Science and Data Science at MLR Institute of Technology (B.Tech ’28). I’ve won five hackathons and contributed to [CGAL](https://github.com/CGAL/cgal/pull/9731).

When a model scores suspiciously well, I wonder, *did it see the test data?* I built [Spliv](https://github.com/zorox06/holdout-audit) to check. With [SupportLens](https://github.com/zorox06/supportlens), I’m exploring when an AI agent should hand a question to a human.

<a href="https://github.com/zorox06/holdout-audit"><img width="100%" src="./assets/leakage.svg" alt="Animated demo: one test sample also appears in the training set. Spliv flags the overlap, and the repaired split comes back clean." /></a>

## <img src="./assets/pad.svg" width="30" alt=""> &nbsp;Selected projects

<p align="center">
  <a href="https://github.com/zorox06/holdout-audit"><img width="49%" src="./assets/spliv.svg" alt="Spliv · Python package for finding train/test leakage" /></a>
  <a href="https://github.com/zorox06/Datawise"><img width="49%" src="./assets/datawise.svg" alt="Datawise AI · Analyze CSV files in the browser with Next.js and TypeScript" /></a>
  <br>
  <a href="https://github.com/zorox06/supportlens"><img width="49%" src="./assets/support.svg" alt="SupportLens · LangGraph and Gemini agent that answers with citations" /></a>
  <a href="https://github.com/zorox06/vital-watch"><img width="49%" src="./assets/vitals.svg" alt="VitalWatch · Flask and React prototype for streaming patient vitals" /></a>
</p>

**[Try Spliv in Google Colab](https://colab.research.google.com/github/zorox06/holdout-audit/blob/main/examples/colab_quickstart.ipynb)**. Catch a deliberately leaked sample, then check a clean split before training a classifier.

<details>
<summary><strong>Inside the four projects</strong> · Methods and design choices</summary>

- **[Spliv](https://github.com/zorox06/holdout-audit)** runs five checks on CSV files or pandas DataFrames, including duplicate rows, shared entities and time ordering. It produces HTML and JSON reports and exit codes for CI.
- **[Datawise AI](https://github.com/zorox06/Datawise)** runs column type inference, IQR outlier detection and Pearson correlation in the browser. It generates six chart types and a Markdown report.
- **[SupportLens](https://github.com/zorox06/supportlens)** indexes four document formats in Chroma. When retrieval is weak, the agent retries, checks citations and drafts a support ticket if the evidence still falls short.
- **[VitalWatch](https://github.com/zorox06/vital-watch)** streams vitals to dashboards and uses Z-scores, IQR thresholds and linear regression to flag unusual readings and estimate trends.

</details>

## <img src="./assets/computer.svg" width="30" alt=""> &nbsp;Skills &amp; stack

<p align="center">
  <img width="510" src="https://skillicons.dev/icons?i=python,c,r,ts,js,dart,sklearn,postgres,mysql,supabase,react,nextjs,flutter,fastapi,flask,git,github,linux,cmake,vercel&amp;perline=10" alt="Python, C, R, TypeScript, JavaScript, Dart, scikit-learn, PostgreSQL, MySQL, Supabase, React, Next.js, Flutter, FastAPI, Flask, Git, GitHub, Linux, CMake and Vercel" />
</p>

| Area | Skills and tools |
| :--- | :--- |
| **Languages** | Python, C, SQL, R, TypeScript, JavaScript, Dart |
| **Data engineering** | pandas, PySpark, Databricks, PostgreSQL, MySQL, Supabase Realtime, Google Colab, Kaggle |
| **Analysis** | Data cleaning, exploratory data analysis, descriptive statistics, skewness, Pearson correlation, visualization, PapaParse, Recharts |
| **Machine learning** | scikit-learn, linear regression, random forests, time-series forecasting, anomaly detection, Z-scores, IQR, model validation, leakage detection |
| **AI agents** | LangChain, LangGraph, RAG, MCP servers, agent harnesses, Gemini, Chroma, LLM APIs, agentic coding |
| **Web & mobile** | React, Next.js, Flutter, FastAPI, Flask, Streamlit, REST APIs, Vercel |
| **Engineering** | Git, GitHub, CMake, Linux, operating systems, data structures and algorithms, regression testing, CI |
| **Blockchain** | Algorand, prediction markets |

## <img src="./assets/cup.svg" width="30" alt=""> &nbsp;Hackathons &amp; open source

- **Hackathons**. Datawise AI won at Vercel Hyderabad. An Algorand prediction market won the blockchain track at Rampage v2.6.
- **[CGAL contributor](https://github.com/CGAL/cgal/pull/9731)**. I tracked a failed CMake check to the order of three static libraries. My fix for MPFI linking was merged in PR #9731.
- **Algorand Club Lead**. I was selected to organize blockchain events on campus.

<details>
<summary><strong>Training, credentials and challenge results</strong></summary>

- **IIIT Hyderabad, iHub-Data** · Six-month AI and machine learning program, Certificate of Competency.
- **Oracle Cloud Infrastructure** · [2025 Certified AI Foundations Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=5197EA9BF4129B19E2240166DA28D73E50273C6C6D1BDAEEE8824CCAC521C57D).
- **[Gas turbine energy prediction](https://goproov.com/verify/b3c3b03c864c4717c04feed2666b006ae898c826bd18d8644d7b27e6691f9e1f)** · My random forest reached an MAE of 1.532 MWh on a chronological validation split. It still underestimated output at high load.
- **[IBM code modernization challenge](https://goproov.com/verify/4ff6ee05303c8a64e68b11d53624dfc1116132efc5cb5d9779c233d298f175f0)** · Fixed mileage conversion, missing readings and nightly reports in a fleet maintenance application.

</details>

## <img src="./assets/gem.svg" width="28" alt=""> &nbsp;Side quests

I’m rated 1800 on [chess.com](https://www.chess.com/member/akshaiee). What happens if you borrow a rating system from chess and put it on a badminton court? [Strivo](https://striv0.vercel.app) tracks live scores, tournament brackets and Elo ratings. [Here’s the scoring code](https://github.com/zorox06/strivo).

<a href="https://github.com/zorox06/strivo"><img width="100%" src="./assets/rally.svg" alt="A chess pawn and a knight play badminton. Both start at 500 Elo; the pawn wins and they finish on 520 and 480." /></a>

I also built [GATE Mock Lab](https://github.com/zorox06/gate-mock-lab) for timed exam practice and [Schoolday](https://github.com/zorox06/school-erp) for teachers, students and families.

<p align="center"><a href="https://www.linkedin.com/in/akshaysekharb"><strong>Connect on LinkedIn</strong></a> &nbsp; ✦ &nbsp; <a href="https://github.com/zorox06/zorox06/issues/new"><strong>Ask a question</strong></a></p>

<img src="./assets/roof.svg" alt="A pixel cat on a rooftop in Hyderabad" width="100%" />

<!-- activity check -->

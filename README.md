<p><picture>
  <source media="(max-width: 720px)" srcset="./assets/portfolio/hady-abohany-mobile.jpg">
  <img src="./assets/portfolio/hady-abohany.jpg" width="100%" alt="Hady Abohany, AI Engineer. An illustrated workstation overlooking Mars.">
</picture></p>

**I build AI assistants and the Python APIs behind them.** I focus on how models find reliable sources, choose tools and respond when they lack evidence.

## Selected projects

<h3><a href="https://github.com/HadyAbohany/End-to-End-Business-Analytics-Decision-Platform"><picture>
  <source media="(max-width: 920px)" srcset="./assets/portfolio/olist-wide.png">
  <img align="left" src="./assets/portfolio/olist.png" alt="An illustrated demand forecast beside shipping parcels and a delivery truck">
</picture></a>Olist decision platform</h3>

<p>I built shipping and planning dashboards for our DEPI team. In a 12-week test with 43 sellers, our model’s mean absolute error was <strong>1.80 orders per seller per week</strong>. Using the previous week’s count gave 2.03.</p>
<p><code>Time&nbsp;series</code> <code>Ridge&nbsp;regression</code> <code>SQL</code><br>
<a href="https://github.com/HadyAbohany/End-to-End-Business-Analytics-Decision-Platform">Platform</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/End-to-End-Business-Analytics-Decision-Platform/blob/main/app/inference/planning.py">Planning API</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/End-to-End-Business-Analytics-Decision-Platform/blob/main/notebooks/weekly_order_planning.ipynb">Notebook</a><br clear="both"></p>

<h3><a href="https://github.com/HadyAbohany/SURVORA"><picture>
  <source media="(max-width: 920px)" srcset="./assets/portfolio/nova-wide.png">
  <img align="left" src="./assets/portfolio/nova.png" alt="A rover near a Mars research station">
</picture></a>NOVA for SURVORA</h3>

<p>I built a bilingual assistant for a Mars simulation. It combines the player’s mission data with NASA references to explain events such as a drop in solar power during a dust storm.</p>
<p><code>FastAPI</code> <code>Gemini</code> <code>Pydantic</code> <code>Integration&nbsp;testing</code><br>
<a href="https://github.com/HadyAbohany/SURVORA/tree/main/backend">Backend</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/SURVORA/blob/main/docs/LIVE_VERIFICATION.md">44 tests passed</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/SURVORA/tree/main/backend/unity">Unity bridge</a><br clear="both"></p>

<h3><a href="https://github.com/HadyAbohany/DynamicRAG"><picture>
  <source media="(max-width: 920px)" srcset="./assets/portfolio/dynamic-rag-wide.png">
  <img align="left" src="./assets/portfolio/dynamic-rag.png" alt="A magnifying glass highlights a passage in an open book">
</picture></a>Dynamic RAG</h3>

<p>Users can upload a guideline PDF, ask a question and get a page citation. I combined keyword and vector search, then reranked the matches to find the passage supporting each answer.</p>
<p><code>BM25</code> <code>ChromaDB</code> <code>Reranking</code> <code>Streamlit</code><br>
<a href="https://github.com/HadyAbohany/DynamicRAG">Repository</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/DynamicRAG/blob/main/src/ingestion.py">PDF ingestion</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/DynamicRAG/blob/main/src/retrieval.py">Retrieval</a><br clear="both"></p>

<h3><a href="https://github.com/HadyAbohany/Ecommerce-AI-Agent"><picture>
  <source media="(max-width: 920px)" srcset="./assets/portfolio/ecommerce-wide.png">
  <img align="left" src="./assets/portfolio/ecommerce.png" alt="A small robot preparing an order">
</picture></a>E-commerce AI agent</h3>

<p>I connected a shopping assistant to store policies and inventory. It looks up return rules in documents and calls database tools to check stock, place orders and update quantities.</p>
<p><code>Function&nbsp;calling</code> <code>PostgreSQL</code> <code>SQLAlchemy</code><br>
<a href="https://github.com/HadyAbohany/Ecommerce-AI-Agent">Repository</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/Ecommerce-AI-Agent/blob/main/app/agent/core.py">Tool selection</a> &nbsp;·&nbsp; <a href="https://github.com/HadyAbohany/Ecommerce-AI-Agent/blob/main/app/db/queries.py">Order logic</a><br clear="both"></p>

## More projects

### [ClinicalAI](https://github.com/HadyAbohany/Diabetic-Foot-RAG)

I wrote a [10-question evaluation](https://github.com/HadyAbohany/Diabetic-Foot-RAG/blob/main/generation_eval_results.txt) for a clinical guideline search prototype. It checks whether the assistant cites the right pages and declines questions outside the source material.

`Python` `LLM evaluation` `Citation checks`

### [SkyControl](https://github.com/HadyAbohany/SkyControl)

I modeled flights, runways and emergency priorities in Java. A live radar lets users switch between automatic scheduling and manual control. [Watch the 45-second demo](https://github.com/HadyAbohany/SkyControl/blob/main/docs/SkyControl-demo.mp4).

`Java` `JavaFX` `Object-oriented design`

<details><summary><strong>Engineering decisions and tests</strong></summary>

- **Forecasting.** I compared weekly demand estimates with a baseline that repeats the previous week’s order count. The [planning notebook](https://github.com/HadyAbohany/End-to-End-Business-Analytics-Decision-Platform/blob/main/notebooks/weekly_order_planning.ipynb) keeps the test weeks after the training period.
- **Game state.** NOVA checks [proposed actions and source IDs](https://github.com/HadyAbohany/SURVORA/blob/main/backend/app/assistant.py) against the current mission. [Integration tests](https://github.com/HadyAbohany/SURVORA/blob/main/backend/tests/test_integration.py) cover fallback responses when Gemini is unavailable.
- **Document search.** I built a [separate index for each uploaded PDF](https://github.com/HadyAbohany/DynamicRAG/blob/main/src/ingestion.py). A cross-encoder reranks the combined keyword and semantic matches.
- **Order handling.** The [order function](https://github.com/HadyAbohany/Ecommerce-AI-Agent/blob/main/app/db/queries.py) checks stock before it records a purchase and decrements inventory in one transaction.
- **Evaluation.** The [ClinicalAI test script](https://github.com/HadyAbohany/Diabetic-Foot-RAG/blob/main/src/generation_eval.py) scores citations and refusals. Answer correctness still requires a separate review.
- **Simulation.** A separate [scheduling policy](https://github.com/HadyAbohany/SkyControl/blob/main/src/main/java/skycontrol/simulation/FuelAwarePolicy.java) lets me [test runway decisions](https://github.com/HadyAbohany/SkyControl/blob/main/src/test/java/skycontrol/SimulationTest.java) independently of the radar interface.
</details>

## Get in touch

My background is in Systems & Computers Engineering. For AI engineering roles or project collaborations, email me at **[hadyabohany@gmail.com](mailto:hadyabohany@gmail.com)**.

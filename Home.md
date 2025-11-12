<html>
<body>
<!--StartFragment--><h1 data-start="305" data-end="370">🧩 Team Delegation Plan for the Law Firm Chatbot (Internal LLM)</h1>
<p data-start="372" data-end="576">This document describes the team roles, responsibilities, and development workflow for the internal <strong data-start="472" data-end="497">Legal Chatbot Project</strong> built using <strong data-start="510" data-end="554">Ollama + LangChain + FastAPI + Streamlit</strong> on <strong data-start="558" data-end="575">AWS Free Tier</strong>.</p>
<hr data-start="578" data-end="581">
<h2 data-start="583" data-end="606">🏗️ Project Overview</h2>
<p data-start="608" data-end="835">The chatbot helps the law firm’s staff and lawyers interact with internal documents (contracts, legal acts, case summaries) via natural language.<br data-start="753" data-end="756">
It runs locally or on AWS EC2 with full data privacy and no external API calls.</p>
<p data-start="837" data-end="857"><strong data-start="837" data-end="857">Core Components:</strong></p>
<ul data-start="858" data-end="1124">
<li data-start="858" data-end="911">
<p data-start="860" data-end="911">🧠 <strong data-start="863" data-end="873">Ollama</strong> – Local LLM runtime (LLaMA 3 / Phi-3)</p>
</li>
<li data-start="912" data-end="964">
<p data-start="914" data-end="964">⚙️ <strong data-start="917" data-end="928">FastAPI</strong> – Backend API and RAG orchestration</p>
</li>
<li data-start="965" data-end="1031">
<p data-start="967" data-end="1031">🔗 <strong data-start="970" data-end="992">LangChain + Chroma</strong> – Retrieval-Augmented Generation (RAG)</p>
</li>
<li data-start="1032" data-end="1077">
<p data-start="1034" data-end="1077">💬 <strong data-start="1037" data-end="1050">Streamlit</strong> – Web-based chat interface</p>
</li>
<li data-start="1078" data-end="1124">
<p data-start="1080" data-end="1124">☁️ <strong data-start="1083" data-end="1106">AWS EC2 (Free Tier)</strong> – Deployment host</p>
</li>
</ul>
<hr data-start="1126" data-end="1129">
<h2 data-start="1131" data-end="1166">👥 Team Roles &amp; Responsibilities</h2>
<html>
<body>
<!--StartFragment--><h2 data-start="430" data-end="465">👥 Team Roles &amp; Responsibilities</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Role | Name / Alias | Primary Focus | Deliverables
-- | -- | -- | --
Person A – Infrastructure & Deployment Engineer | TBD | Set up AWS EC2, install Ollama, configure network and deployment environment. | Running EC2 instance with Ollama and accessible ports.
Person B – Backend & LLM Integration Engineer | TBD | Build FastAPI + LangChain backend, connect to Ollama, and manage vector database (Chroma). | Functional /chat API with RAG pipeline integrated.
Person C – Frontend & Knowledge Curator | TBD | Develop Streamlit chat interface and prepare legal documents for embeddings. | Chat UI connected to backend and embedded legal corpus.

</div></div><!--EndFragment-->
</body>
</html>
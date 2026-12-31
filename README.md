# Mbissane Sagna

I'm a Data & AI engineer in Paris. I build LLM agents, retrieval systems and deep learning models, currently as an R&D apprentice at ENGIE Lab CRIGEN while finishing my engineering degree at ESILV. I work in French, English and German.

Available from 15 March 2027 for an internship, and from September 2027 for a full-time job.

[Website](https://mbissane-s.github.io) | [LinkedIn](https://www.linkedin.com/in/mbissane-sagna) | [Resume (PDF)](https://mbissane-s.github.io/Resume_Mbissane_SAGNA_2026.pdf) | [mbissane.sagna@gmail.com](mailto:mbissane.sagna@gmail.com)

## Projects

**[chess-engine](https://github.com/mbissane-s/chess-engine)**: a chess engine in Python whose search I wrote from scratch, with two ways of judging a position: handwritten rules, or a small neural network trained on almost 1 million Lichess positions. The network is better at guessing who wins real games (69.1% against 67.6%), but loses to the handwritten rules: 31 wins, 5 draws and 64 losses.

[![A game between the two versions of the engine, won by the handwritten rules](chess-engine.gif)](https://mbissane-s.github.io/#projects)

You can also [play against it](https://mbissane-s.github.io/#projects) in the browser.

**[mini-gpt-moliere](https://github.com/mbissane-s/mini-gpt-moliere)**: a character-level GPT written from scratch in PyTorch and trained on the complete works of Molière. Validation loss goes from 2.48 (bigram baseline) to 1.37 (6 blocks, 2.7M parameters), in 30 minutes of training on a MacBook Air.

[![Text written by the four models, from the bigram to the 6-block transformer](mini-gpt.gif)](https://mbissane-s.github.io/#projects)

The trained model also runs in the browser: [try it here](https://mbissane-s.github.io/#projects).

In progress:

- [velib-forecast](https://github.com/mbissane-s/velib-forecast): will there still be a bike at this Vélib' station in 30 minutes? Currently collecting the data, every 15 minutes.
- Filling gaps in financial price series with LSTM and GRU models (final-year project).

## Stack

| | |
|---|---|
| Languages | Python, SQL, R, C++ |
| Machine learning | PyTorch, scikit-learn, pandas, NumPy |
| LLM and retrieval | Claude API, sentence-transformers, cross-encoder reranking |
| Data and cloud | PostgreSQL, AWS RDS, MariaDB, RDF / SPARQL |
| Visualization | Power BI, Tableau, Excel (VBA) |

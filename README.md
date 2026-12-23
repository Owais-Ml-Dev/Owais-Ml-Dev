<!-- HEADER: animated name, split into its real GPT-2 tokens. Files: header-dark.svg, header-light.svg -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg" />
  <img alt="Owais Shaikh, LLM engineer working on transformers, fine-tuning, text generation and LLM backends" src="./header-light.svg" width="100%" />
</picture>

<!-- INTRO: focus, current job, contact -->
I take language models apart to see how they work, then build with them. The numbers under my name are its real GPT-2 token IDs.

Currently a Junior AI/ML Engineer at Fidar Imex, Mumbai · [LinkedIn](https://www.linkedin.com/in/mohammed-owais-shaikh-ai/) · [Email](mailto:owais.shaikh.ml.engineer@gmail.com)

<!-- MAIN PROJECT: one LLM, stage by stage -->
### Inside a language model

[**GPT-style transformer**](https://github.com/Owais-Ml-Dev/GPT-built-from-Scratch): GPT-2's architecture written in PyTorch, then taught to follow instructions.

| | Stage | What happens |
| :--- | :--- | :--- |
| `1` | **Tokenize** | Byte-pair encoding with a 50,257-token vocabulary |
| `2` | **Attend** | 12 transformer blocks, 12 causal attention heads each, 1,024-token context |
| `3` | **Load** | OpenAI's pretrained GPT-2 124M weights, mapped into my own layers |
| `4` | **Fine-tune** | 40,000 instruction samples with loss masking and early stopping |
| `5` | **Generate** | Temperature and top-k sampling |

<!-- MORE: click to expand -->
<details>
<summary>LLM toolkit</summary>
<br/>

**Models:** PyTorch, tiktoken, Gemini API<br/>
**Backends:** Python, FastAPI, PostgreSQL, Redis, Pytest

</details>

<details>
<summary>Before LLMs</summary>
<br/>

[Speech emotion recognition](https://github.com/Owais-Ml-Dev/Speech-Emotion-Recognition-with-librosa) · [Drowsiness detection](https://github.com/Owais-Ml-Dev/Drowsiness-Detection-System) · [Face recognition attendance](https://github.com/Owais-Ml-Dev/Attendance_System) · [Movie recommender](https://github.com/Owais-Ml-Dev/Movie-Recomendation-System-)

</details>

<details>
<summary>Background</summary>
<br/>

- BTech in Computer Science (AI & ML), M. H. Saboo Siddik College of Engineering, 2025, CGPI 8.44
- Smart India Hackathon 2023 Grand Finalist, leading a team of six ([certificate](https://drive.google.com/file/d/1aAw4brjEdgk7V-FAcAVVH7JtOih5kpQw/view))
- 2nd Runner-Up, CIIA National Competition, leading a team of four ([certificate](https://drive.google.com/file/d/1UBc7V9H57dBHvH4cNDfI0Xs84NKO-uLJ/view))

</details>

<!-- NEXT -->
**Next token:** RAG, LLM evaluation and AI agents.

# EngineerIA · Trilha de engenharia de IA

Os seis módulos vão da primeira integração com um modelo em Python até um agente de vendas com decisões tipadas. Para começar, siga as [instruções de instalação](#instalação) e abra o primeiro módulo.

## Módulos
<div align="center">
<img src="./assets/roadmap.png" alt="Roadmap" width="1000"/>
</div>


## 🧱 [Bloco 1 — Fundamentos da Engenharia de IA](./01-fundamentals)

A base necessária para construir aplicações modernas de IA em produção.

Este bloco ensina como desenvolver software quando o núcleo do sistema é probabilístico, caro e dependente de inferência externa.

### 🎯 Você vai aprender

✔ funcionamento operacional de LLMs  
✔ arquitetura Python para aplicações de IA  
✔ APIs assíncronas e serviços escaláveis  
✔ contratos estruturados de dados  
✔ integração SQL + Vector DB

---

### 📦 Módulos

| #  | Módulo                                                               | Tema                               |
| -- | -------------------------------------------------------------------- | ---------------------------------- |
| 01 | [Profissão AI Engineer](./01-fundamentals/01-ai-engineer-profession) | Mercado e papel profissional       |
| 02 | [Fundamentos de LLMs](./01-fundamentals/02-llm-fundamentals)         | Tokenização, contexto e geração    |
| 03 | [Python Moderno](./01-fundamentals/03-python-for-ai)                 | Ambiente, tipagem e arquitetura    |
| 04 | [FastAPI Backend](./01-fundamentals/04-fastapi)                      | APIs assíncronas                   |
| 05 | [Modelagem de Dados](./01-fundamentals/05-data-modeling)             | JSON Schema e outputs estruturados |
| 06 | [Bancos SQL + Vetoriais](./01-fundamentals/06-databases)             | Armazenamento híbrido              |

---

## 📚 [Bloco 2 — Sistemas RAG](./02-rag)

Este bloco ensina como conectar modelos de IA a dados reais.

RAG em produção envolve ingestão robusta, busca híbrida, avaliação contínua e arquitetura observável.

### 🎯 Você vai aprender

✔ pipeline completo de ingestão de documentos  
✔ chunking profissional e modelagem semântica  
✔ embeddings modernos e indexação vetorial  
✔ estratégias híbridas de retrieval  
✔ avaliação automática com RAGAS  
✔ deploy seguro e otimizado

---

### 📦 Módulos

| #  | Módulo                                                               | Tema                    |
| -- | -------------------------------------------------------------------- | ----------------------- |
| 01 | [Fundamentos de RAG](./02-rag/01-rag-fundamentals)                   | Arquitetura mental      |
| 02 | [Ingestão e Pipelines](./02-rag/02-ingestion-pipeline)               | ETL para IA             |
| 03 | [Embeddings](./02-rag/03-embeddings)                                 | Representação semântica |
| 04 | [Vector DBs](./02-rag/04-vector-dbs)                                 | Indexação e performance |
| 05 | [Retrieval Strategies](./02-rag/05-retrievers)                       | Hybrid + reranking      |
| 06 | [RAG Agents](./02-rag/06-rag-agent)                                  | LangChain vs LlamaIndex |
| 07 | [Graph RAG](./02-rag/07-graph-rag)                                   | Knowledge Graphs        |
| 08 | [Evaluation](./02-rag/08-evaluation)                                  | RAGAS + tracing         |
| 09 | [RAG em Produção](./02-rag/09-rag-production)                        | Segurança e custos      |

---

## 🤖 [Bloco 3 — Sistemas de Agentes de IA](./03-ai-agents)

Agentes são sistemas de software com autonomia controlada.

Este bloco ensina como projetar, orquestrar e operar agentes confiáveis em produção.

### 🎯 Você vai aprender

✔ diferença real entre workflow e agente  
✔ arquiteturas modernas de agentes  
✔ tool calling estruturado  
✔ grafos de estado com LangGraph  
✔ memória persistente  
✔ multi-agent design  
✔ guardrails e segurança

---

### 📦 Módulos

| #  | Módulo                                                       | Tema                        |
| -- | ------------------------------------------------------------ | --------------------------- |
| 01 | [Fundamentos](./03-ai-agents/01-agent-fundamentals)          | O que são agentes           |
| 02 | [Meu Primeiro Agente de IA](./03-ai-agents/02-my-first-agent)| Primeiros passos            |
| 03 | [LangGraph](./03-ai-agents/03-langgraph-orchestration)      | Orquestração real           |
| 04 | [Memory Systems](./03-ai-agents/04-memory-systems)           | Persistência                |
| 05 | [Tools/MCP](./03-ai-agents/05-tools-mcp)                     | Integrações modernas        |
| 06 | [Human-in-the-loop](./03-ai-agents/06-human-in-the-loop)      | Aprovação humana            |
| 07 | [Multi-Agent Systems](./03-ai-agents/07-multi-agents)        | Delegação e supervisão      |
| 08 | [Deep-Agent](./03-ai-agents/08-deep-agents)                  | O que há por debaixo do capô |
| 09 | [Agentes de IA em Produção](./03-ai-agents/09-agents-in-production)| Projeto Final             |


---

## 🖥️ [Bloco 4 — OCR](./04-ocr)

Aqui a engenharia encontra o hardware e os pipelines de documentos.

Este bloco ensina como rodar modelos localmente, otimizar inferência e construir pipelines OCR robustos.

### 🎯 Você vai aprender

✔ decisão API vs Open Source  
✔ ecossistema Hugging Face real  
✔ inferência local e produção com vLLM  
✔ otimização de GPU e VRAM  
✔ fundamentos de OCR moderno  
✔ pipelines document intelligence

---

### 📦 Módulos

| #  | Módulo                                                     | Tema                           |
| -- | --------------------------------------------------------- | ------------------------------ |
| 01 | [OCR Fundamentals](./04-ocr/01-ocr-fundamentals)           | Layout + texto + estrutura     |
| 02 | [OCR Pipelines](./04-ocr/02-ocr-pipelines)                 | Pipeline completo              |
| 03 | [Document Intelligence](./04-ocr/03-document-intelligence) | Docling + Azure                |
| 04 | [VLMs e Multimodais](./04-ocr/04-vlm-multimodals)          | Modelos locais e VLMs frontier |
| 05 | [Frameworks de Serving](./04-ocr/05-serving-frameworks)    | HuggingFace + vLLM             |
| 06 | [Projeto Final](./04-ocr/06-final-project)                 | Receipt OCR API                |


---

## 🧪 [Bloco 5 — Fine-Tuning e Especialização de Modelos](./05-fine-tuning)

Este bloco ensina quando treinar modelos — e principalmente quando não treinar.

### 🎯 Você vai aprender

✔ diferença entre Fine-Tune e RAG  
✔ estratégias modernas de adaptação (LoRA, QLoRA)  
✔ preparação profissional de datasets  
✔ avaliação estrutural antes e depois do treino  
✔ workflow completo de treino com PEFT/LoRA  
✔ deploy local via llama.cpp + GGUF (API OpenAI-compatible)

---

### 📦 Módulos

| #  | Módulo                                                                       | Tema                        |
| -- | ---------------------------------------------------------------------------- | --------------------------- |
| 01 | [Fundamentos de Fine-Tuning](./05-fine-tuning/01-fine-tuning-fundamentals)   | Conceitos e Adaptação       |
| 02 | [Raio-X: Prompt vs RAG vs FT](./05-fine-tuning/02-x-ray-fine-tunning)        | Decisão arquitetural        |
| 03 | [Pipeline: Planejamento e Dataset](./05-fine-tuning/03-pipeline)             | Dataset e geração sintética |
| 04 | [Treino, Avaliação e Deploy Local](./05-fine-tuning/04-train-deploy)         | LoRA, métricas e deploy     |

---

## 🎯 [Bloco 6 — Modelos de Decisão (System One Models)](./06-decision-models)

Este bloco cobre as chamadas que roteiam, classificam, bloqueiam e verificam. Um modelo de decisão responde essas perguntas sem gerar texto, e você mede a diferença em tokens e latência.

### 🎯 Você vai aprender

✔ o que é um modelo de decisão e como ele se compara a um LLM  
✔ os três tipos de pergunta: Choice, Noul e Score  
✔ quando usar o Jev e quando usar um LLM  
✔ o Laya, um modelo de decisão open source com a mesma API  
✔ um agente híbrido em LangGraph: o Jev decide, o LLM escreve

---

### 📦 Módulos

| #  | Módulo                                                                         | Tema                                  |
| -- | ------------------------------------------------------------------------------ | ------------------------------------- |
| 01 | [Fundamentos de Modelos de Decisão](./06-decision-models/01-decision-fundamentals) | Jev × GPT-5.6 Luna × Sonnet 5.5       |
| 02 | [Choice](./06-decision-models/02-choice)                                       | Classificação de documentos e escolha de tool          |
| 03 | [Noul](./06-decision-models/03-noul)                                           | Checklist, guardrail e auditoria de edital |
| 04 | [Score](./06-decision-models/04-score)                                         | Ranking de currículos e juiz de respostas |
| 05 | [Projeto Final](./06-decision-models/05-final-project)                         | Agente de vendas com decisões tipadas |

---

## Instalação

Com Git e [uv](https://docs.astral.sh/uv/) instalados, execute os comandos abaixo.

```bash
git clone https://github.com/alexsandercoelho/EngineerIA.git
cd EngineerIA/ai-engineer-roadmap
uv sync
```

Para os exemplos que precisam de credenciais, copie `.env.example` para `.env` e preencha apenas as variáveis usadas pelo exercício. Mantenha o arquivo `.env` fora do Git.

Comece pelos [fundamentos](./01-fundamentals/). Consulte o README de cada módulo para configurar os serviços adicionais.

## Licença

[Licença MIT e créditos do material original](./LICENSE).

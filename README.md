# MusicGen — Text-to-Music & Melody Conditioning Experiments

Experimentos com os modelos **MusicGen** (Meta AI / AudioCraft) para geração musical a partir de texto (**Text-to-Music — TTM**) e condicionamento por melodia (**Melody-to-Music — MTTM**), comparando as variantes `musicgen-small`, `musicgen-large` e `musicgen-melody`.

## Conteúdo do Repositório

- **Amostras Text-to-Music (`results/small/` e `results/large/`):** comparação qualitativa entre `musicgen-small` e `musicgen-large` em estilos variados (Bossa Nova, Brazil, Funk, Indie, Metal, Reggae e Samba).
- **Amostras Melody Conditioning (`results/melody/`):** transferência de estilo musical (*Pop*, *Rap* e *Rock*) a partir de melodias de referência (`results/melody/original/`: Bach, Beethoven, Mozart, Darth Vader's Theme e Flamengo).
- **Prompts e Traduções (`data/TTM.csv` e `data/MTTM.csv`):** tabelas com as colunas `Tag`, `Prompt` e `Tradução` utilizadas nos experimentos de geração.
- **Notebooks:**
  - `MusicGen_test.ipynb`: notebook exploratório com Hugging Face `transformers` (`facebook/musicgen-small`) cobrindo geração incondicional, text-to-music e continuação de áudio.
  - `MusicGen_long_colab.ipynb`: launcher rápido para subir a interface web do AudioCraft no Google Colab com GPU.

## Referências Técnicas

- **MusicGen:** Copet et al., *Simple and Controllable Music Generation* — [arXiv:2306.05284](https://arxiv.org/abs/2306.05284)
- **FAD (Fréchet Audio Distance):** Kilgour et al., *Fréchet Audio Distance: A Metric for Evaluating Music Enhancement Algorithms* — [arXiv:1812.08466](https://arxiv.org/abs/1812.08466)
- **CLAP:** Wu et al., *Large-Scale Contrastive Language-Audio Pretraining with Feature Fusion and Keyword-to-Caption Augmentation* — [arXiv:2211.06687](https://arxiv.org/abs/2211.06687)

## Como Executar

```bash
git clone https://github.com/talesnobre/MusicGen.git
cd MusicGen

python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\Scripts\activate

pip install -r requirements.txt
jupyter notebook MusicGen_test.ipynb
```

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](./LICENSE) para mais detalhes.

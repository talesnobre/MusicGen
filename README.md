# MusicGen — Text-to-Music & Melody Conditioning Experiments

Experimentos com os modelos **MusicGen** (Meta AI / AudioCraft) para geração musical a partir de texto (**Text-to-Music — TTM**) e condicionamento por melodia (**Melody-to-Music — MTTM**), comparando as variantes `musicgen-small`, `musicgen-large` e `musicgen-melody`.

## Experimentos Realizados

- **Text-to-Music (`results/small/` e `results/large/`):** comparação qualitativa e quantitativa entre os modelos `small` e `large` gerando estilos variados (Bossa Nova, Brazil, Funk, Indie, Metal, Reggae e Samba).
- **Melody Conditioning (`results/melody/`):** transferência de estilo musical (*Pop*, *Rap* e *Rock*) preservando melodias clássicas de referência (`results/melody/original/`: Bach, Beethoven, Mozart, Darth Vader's Theme e Flamengo).
- **Avaliação (`data/TTM.csv` e `data/MTTM.csv`):** métricas e resultados coletados nos experimentos (baseados em **FAD** e **CLAP**).

## Referências Técnicas

- **MusicGen:** Copet et al., *Simple and Controllable Music Generation* — [arXiv:2306.05284](https://arxiv.org/abs/2306.05284)
- **FAD (Fréchet Audio Distance):** Kilgour et al., *Fréchet Audio Distance: A Metric for Evaluating Music Enhancement Algorithms* — [arXiv:1812.08466](https://arxiv.org/abs/1812.08466)
- **CLAP:** Wu et al., *Large-Scale Contrastive Language-Audio Pretraining with Feature Fusion and Keyword-to-Caption Augmentation* — [arXiv:2211.06687](https://arxiv.org/abs/2211.06687)

## Como Executar

### Localmente (Python 3.10+ / GPU recomendada)

```bash
git clone https://github.com/talesnobre/MusicGen.git
cd MusicGen

python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\Scripts\activate

pip install -r requirements.txt
jupyter notebook MusicGen_test.ipynb
```

### Google Colab (Gradio WebUI)

Abra `MusicGen_long_colab.ipynb` no Google Colab com acelerador **GPU (T4 ou superior)** para subir rapidamente a interface web do AudioCraft.

## Estrutura do Repositório

```text
MusicGen/
├── MusicGen_test.ipynb          # Notebook principal de testes com Transformers / MusicGen
├── MusicGen_long_colab.ipynb    # Launcher rápido do AudioCraft WebUI no Google Colab
├── data/
│   ├── TTM.csv                  # Resultados dos testes Text-to-Music
│   └── MTTM.csv                 # Resultados dos testes Melody-to-Music
├── results/
│   ├── small/                   # Amostras geradas com musicgen-small
│   ├── large/                   # Amostras geradas com musicgen-large
│   └── melody/                  # Áudios originais + remixes Pop, Rap e Rock
├── requirements.txt
└── LICENSE
```

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](./LICENSE) para mais detalhes.

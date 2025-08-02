## 🟨 **PoC 1 — Data Augmentation**

*Investigar quais augmentations preservam as emoções e aumentam robustez.*

### Entregáveis:

* [ ] Scripts com augmentations: `pitch_shift`, `time_stretch`, `add_noise`, `SpecAugment`.
* [ ] Testes visuais e auditivos dos resultados para diferentes línguas.
* [ ] Dataset aumentado salvo em nova estrutura ou sobrescrita controlada.
* [ ] Treinamento com dados aumentados vs originais (CNN simples).
* [ ] Comparação de métricas com e sem augmentation.

---

## 🟩 **PoC 2 — Extração de Características**

*Garantir que os dados de entrada são viáveis para todos os idiomas e consistentes para o treinamento.*

### Entregáveis:

* [X] Script de carregamento e leitura de arquivos `.wav` com normalização do áudio.
* [X] Extração de **MFCC, ZCR, RMS e Chromagram** com configurações ajustáveis.
* [X] Visualização dos espectrogramas / MFCCs para diferentes idiomas.
* [X] Estrutura de pasta ou dicionário `{audio_id: features}` persistida via `.npz`, `.pkl` ou similar.

---

## 🟨 **PoC 3 — CNN 1D Pura (raw ou MFCC)**

*Verificar a capacidade do modelo em capturar padrões emocionais com convoluções simples.*

### Entregáveis:

* [X] Arquitetura CNN 1D simples com input de MFCC ou raw audio.
* [ ] Treinamento com um subset pequeno (ex: 10% de um dataset).
* [ ] Curvas de loss e accuracy.
* [ ] Avaliação com F1-score e confusion matrix.
* [ ] Discussão dos limites de uma abordagem puramente convolucional.

---

## ⬜ **PoC 4 — Modelo Híbrido CNN + RNN/LSTM/GRU**

*Testar se a combinação melhora a detecção de padrões temporais complexos.*

### Entregáveis:

* [ ] Arquitetura híbrida: CNN 1D + LSTM (ou GRU).
* [ ] Treinamento com dataset pré-processado e augmentado.
* [ ] Avaliação com mesmas métricas anteriores.
* [ ] Benchmark contra CNN pura.
* [ ] Visualização de activations e curvas de aprendizado.

---

## ⬜ **PoC 5 — Generalização Multilíngue**

*Avaliar se o modelo treinado em um idioma funciona em outro.*

### Entregáveis:

* [ ] Separação dos datasets por idioma (ex: IEMOCAP vs EMO-DB).
* [ ] Treinamento em idioma A, teste em idioma B.
* [ ] Avaliação de perda de performance cruzada.
* [ ] Discussão sobre a universalidade ou especificidade das emoções na fala.

---

## ⬜ **PoC 6 — Métricas de Avaliação**

*Estabelecer o conjunto de métricas mais informativo para emoções desbalanceadas.*

### Entregáveis:

* [ ] Implementação de `accuracy`, `unweighted accuracy`, `f1-macro`, `confusion matrix`.
* [ ] Relatórios para 2 modelos diferentes (ex: CNN e híbrido).
* [ ] Visualização das métricas por classe.
* [ ] Discussão sobre quais métricas são mais úteis no seu contexto.

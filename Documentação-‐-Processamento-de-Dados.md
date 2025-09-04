# Documentação - Processamento de Dados

## 1. Reorganização dos Datasets e Renomeação dos Arquivos

Com o objetivo de padronizar e facilitar a manipulação dos arquivos de áudio, foram realizadas as seguintes etapas:

1. **Pré-processamento de Áudio**

   * Verificação do formato de cada arquivo (mono ou estéreo).
   * Conversão de arquivos estéreo para mono, quando necessário.

2. **Padronização de Metadados**

   * Extração e verificação de atributos de cada amostra: **idioma**, **gênero** e **emoção**.
   * Definição de um padrão de nomenclatura para todos os arquivos:

     ```
     <idioma>_<gênero>_<emoção>_<id>.wav
     ```

3. **Estruturação de Diretórios**

   * Distribuição dos arquivos em pastas organizadas por **emoção**.
   * Dentro de cada pasta, os áudios são armazenados independentemente de gênero ou idioma, simplificando o gerenciamento.

---

## 2. Balanceamento da Base de Dados

Para evitar **classes desbalanceadas** e viés em modelos de aprendizado de máquina, foi implementado um processo de **equalização** das amostras:

1. **Coleta de Metadados**

   * Percorrimento recursivo dos diretórios do dataset.
   * Extração de informações: idioma, gênero, emoção e ID.
   * Armazenamento em dicionários, mapeando quantitativamente cada categoria.

2. **Cálculo de Referência**

   * Identificação do número máximo de amostras por emoção/idioma.
   * Definição deste valor como referência para o balanceamento.

3. **Duplicação de Amostras**

   * Determinação da quantidade necessária para atingir a paridade.
   * Seleção alternada de amostras masculinas e femininas, garantindo equilíbrio.
   * Uso de um índice circular para distribuir as duplicações uniformemente.
   * Atribuição de novos IDs, evitando conflitos de nomenclatura.

4. **Implementação Técnica**

   * Criação de cópias físicas dos arquivos de áudio.
   * Manutenção da integridade dos metadados.
   * Preservação da proporcionalidade entre gêneros.

---

## 3. Aumento de Dados (Data Augmentation)

Para ampliar a diversidade do dataset e melhorar a generalização dos modelos, foram aplicadas **três transformações principais**, em diferentes combinações e intensidades:

1. **Pitch Shifting**

   * Alteração do tom de voz em semitons.
   * Intervalos diferenciados por gênero:

     * Masculino: valores negativos (−1, −2, −3).
     * Feminino: valores positivos (+1, +2, +3).

2. **Time Stretching**

   * Modificação da velocidade de reprodução.
   * Variações dentro do intervalo **0.9 a 1.1** (aceleração e desaceleração).

3. **Adição de Ruído Branco Gaussiano (AWGN)**

   * Inserção de ruído com **SNR entre 16 e 30 dB**.
   * Intensidade variável conforme configuração definida.

### Estrutura dos Arquivos Aumentados

* Armazenamento em diretórios organizados por **emoção**.
* Nomenclatura dos arquivos inclui:

  ```
  <idioma>_<gênero>_<emoção>_<id>_<aumento>_<intensidade>_<combinação>.wav
  ```

Essa abordagem sistemática expande significativamente o conjunto de treino, aumentando a robustez dos modelos.

---

## 4. Estratégia de Balanceamento de Gênero

Durante o balanceamento e o aumento de dados, foi adotada uma estratégia para **manter a proporcionalidade entre vozes masculinas e femininas**:

* Identificação separada das amostras por gênero em cada combinação de idioma e emoção.
* Distribuição controlada, alternando a seleção em padrão **F-M-F-M**.
* Uso de índices circulares e reversão de ordem para evitar sobreuso de amostras.
* Adaptação automática em casos onde apenas um gênero está disponível.

Esse mecanismo assegura que o dataset expandido não introduza **viés de gênero**, preservando a representatividade demográfica.
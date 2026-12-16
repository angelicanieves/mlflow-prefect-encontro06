# Laboratório Encontro 06 — MLflow e Prefect

Projeto prático de MLOps e Orquestração de Workflows utilizando **MLflow**, **Pandera** e **Prefect** aplicados à classificação do dataset *Wine* (`scikit-learn`).

## Sobre o Projeto

O objetivo desta atividade é rastrear experimentos, comparar métricas, versionar modelos no Model Registry, validar esquemas de dados, empacotar o código e servir o modelo campeão como API REST, finalizando com a orquestração automatizada e *Quality Gate* via Prefect.

### Estrutura de Arquivos

* `pipeline_ml.py` — Treina 3 modelos (`LogisticRegression`, `RandomForest` e `GradientBoosting`) usando runs aninhados no MLflow.
* `registrar_modelo.py` — Consulta o servidor de tracking, identifica o modelo com maior acurácia e o registra no Model Registry com o alias `@champion`.
* `validar_dados.py` — Valida o contrato e os limites dos dados de entrada utilizando `Pandera`.
* `autolog_demo.py` — Demonstra o registro automático de hiperparâmetros e métricas com `mlflow.sklearn.autolog()`.
* `MLproject` e `python_env.yaml` — Definição de empacotamento e ambiente reproduzível para execução via `mlflow run`.
* `exemplo.json` — Payload de exemplo com 13 características químicas para testar predições na API REST.
* `flow_treino.py` — Flow do Prefect que carrega os dados, valida com Pandera, treina os modelos em paralelo e aplica um *Quality Gate* (limiar de acurácia) antes de promover o modelo para `@champion`.

---

## Como Executar

> **Pré-requisitos:** Python 3.12+ e 3 abas de terminal com o ambiente virtual ativado.

### 1. Preparar o Ambiente Virtual

**Windows (PowerShell):**

    python -m venv .venv
    $file = ".venv\Scripts\Activate.ps1"
    (Get-Content $file) -replace '(# SIG # Begin signature block)', "`$env:PREFECT_HOME = `"`$env:VIRTUAL_ENV\..\prefect_home`"`n`n`$1" | Set-Content $file
    .venv\Scripts\Activate.ps1
    pip install -r requirements.txt

**Linux / macOS:**

    python3 -m venv .venv
    echo 'export PREFECT_HOME="$VIRTUAL_ENV/../prefect_home"' >> .venv/bin/activate
    source .venv/bin/activate
    pip install -r requirements.txt

---

### 2. Parte 1 — MLflow (Tracking, Registry, Validação e Serving)

**Terminal 1 — Iniciar o servidor MLflow:**

    mlflow server --host 127.0.0.1 --port 5000 --backend-store-uri sqlite:///mlflow.db

*(Interface disponível em `http://127.0.0.1:5000`)*

**Terminal 2 — Executar etapas de treino, registro, validação e empacotamento:**

    # 1. Treinar os 3 modelos
    python pipeline_ml.py

    # 2. Registrar o melhor modelo com o alias @champion
    python registrar_modelo.py

    # 3. Validar dados com Pandera
    python validar_dados.py

    # 4. Testar captura automática de parâmetros
    python autolog_demo.py

**Executar via MLflow Projects (Terminal 2):**

* **Windows (PowerShell):**

      $env:MLFLOW_TRACKING_URI = "http://127.0.0.1:5000"
      mlflow run . -P n_estimators=200 -P max_depth=8 --experiment-name wine-classification --env-manager local

* **Linux / macOS:**

      export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
      mlflow run . -P n_estimators=200 -P max_depth=8 --experiment-name wine-classification --env-manager local

**Servir o modelo `@champion` como API REST (Terminal 3):**

* **Windows (PowerShell):**

      $env:MLFLOW_TRACKING_URI = "http://127.0.0.1:5000"
      mlflow models serve -m "models:/wine-classifier@champion" --port 5001 --env-manager local

* **Linux / macOS:**

      export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
      mlflow models serve -m "models:/wine-classifier@champion" --port 5001 --env-manager local

**Testar a API (Terminal 2):**

* **Windows (PowerShell):**

      Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5001/invocations -ContentType "application/json" -InFile exemplo.json

* **Linux / macOS:**

      curl -X POST http://127.0.0.1:5001/invocations -H "Content-Type: application/json" -d @exemplo.json

*(Após validar o retorno `{"predictions": [0]}`, encerre a API no Terminal 3 com `Ctrl + C`).*

---

### 3. Parte 2 — Orquestração com Prefect + MLflow

**Terminal 3 — Iniciar o servidor Prefect:**

    prefect config set PREFECT_API_URL=http://127.0.0.1:4200/api
    prefect server start

*(Interface disponível em `http://127.0.0.1:4200`)*

**Terminal 2 — Executar o pipeline orquestrado:**

    # Execução aprovada (limiar padrão >= 0.95 -> promove nova versão para @champion)
    python flow_treino.py

    # Execução reprovada no Quality Gate (limiar 1.01 -> bloqueia promoção e mantém @champion atual)
    python flow_treino.py --limiar 1.01

# Laboratório Encontro 06 — MLflow e Prefect

Projeto prático de MLOps e Orquestração de Workflows utilizando **MLflow**, **Pandera** e **Prefect** aplicados à classificação do dataset *Wine* (`scikit-learn`).

## 📋 Sobre o Projeto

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

## 🚀 Como Executar

> **Pré-requisitos:** Python 3.12+ e 3 abas de terminal com o ambiente virtual ativado.

### 1. Preparar o Ambiente Virtual

**Windows (PowerShell):**
```powershell
python -m venv .venv
$file = ".venv\Scripts\Activate.ps1"
(Get-Content $file) -replace '(# SIG # Begin signature block)', "`$env:PREFECT_HOME = `"`$env:VIRTUAL_ENV\..\prefect_home`"`n`n`$1" \vert{} Set-Content $file
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

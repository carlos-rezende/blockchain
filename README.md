# ⛓️ Blockchain em Python

![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-API-000000)
![Tests](https://img.shields.io/badge/tests-14%20passing-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

Implementação didática de uma **blockchain do zero em Python**, construída para estudo dos fundamentos: blocos encadeados por hash, mineração, transações, carteiras com assinatura digital e sincronização entre nós. Acompanha uma **API REST em Flask** e uma **suíte de testes** (14 testes).

## ✨ Funcionalidades

- **Blocos encadeados** com hash SHA-256 e verificação de integridade da cadeia
- **Mineração** de blocos com prova de trabalho (proof of work)
- **Transações** entre participantes, com verificação de duplicidade
- **Carteiras e assinaturas digitais** — geração de chaves e assinatura das transações
- **Sincronização entre nós** da rede
- **API REST (Flask)** com autenticação JWT para blocos, transações, carteiras, mineração e sync

## 🧱 Stack

Python · Flask · Flask-SocketIO · cryptography · pytest

## 📁 Estrutura

```
src/        # núcleo: block.py, blockchain.py, transaction.py, wallet.py
api/        # API Flask (app.py) e endpoints/ (block, transaction, wallet, mine, sync, blockchain)
test/       # suíte de testes (pytest)
main.py     # demonstração de uso via linha de comando
```

## 🚀 Como rodar

Requer **Python 3.12+**.

```bash
# 1. Dependências
pip install -r requirements.txt

# 2. Demonstração em linha de comando
python main.py

# 3. API REST (Flask)
flask --app api.app run

# 4. Testes
pytest
```

## 🧪 Testes

A suíte cobre criação e integridade de blocos, transações, duplicidade, criptografia/assinaturas, recompensa de minerador, múltiplos nós e desempenho.

```bash
pytest -q
```

---

> Projeto de estudo. Não use estas chaves, segredos ou usuários de exemplo em produção.

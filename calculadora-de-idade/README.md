# Calculadora de idade

API simples em Python com Flask: recebe o nome e a data de nascimento e devolve a idade.

## Rodar

```bash
pip install flask
python calculadora.py
```

## Testar

Envie um `POST` para `http://127.0.0.1:5000/api/v1/calcule`, pelo Postman ou pelo terminal (Git Bash, Mac ou Linux):

```bash
curl -X POST http://127.0.0.1:5000/api/v1/calcule \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","data_nascimento":"15/03/1990"}'
```

| Situação | Resposta |
|---|---|
| Dados corretos | 200, com a idade |
| Falta o nome ou a data | 400, "Todos os parâmetros são obrigatórios" |
| Data fora do formato DD/MM/AAAA | 400, "Formato de data inválido" |

# API de Catálogo Intermediário

**Descrição:** Recebe dados de produtos do ERP para preparação e publicação na VTEX com enriquecimento por IA.

---
## Segurança e Assinatura

Todas as requisições devem conter um cabeçalho HTTP `X-Signature` com a assinatura digital do corpo da requisição.

- O ERP utilizará uma chave **privada** para assinar o conteúdo do `body` (em JSON).
- Nós validaremos a assinatura utilizando a **chave pública** correspondente, que deve ser fornecida previamente.

---
## Endpoints

### `POST /produtos`

**Resumo:** Envia produto para processamento e publicação  
**Descrição:** Recebe um único produto com suas variantes (identificadas por ID). Alguns campos serão enriquecidos por IA.

#### Requisição

- **Content-Type:** `application/json`
- **Body:** Objeto do tipo `Produto`

#### Respostas

- `200 OK` – Produto recebido com sucesso  
- `400 Bad Request` – Erro de validação nos dados enviados

---

## Schemas

### Produto

| Campo      | Tipo     | Obrigatório | Exemplo                                | Descrição                           |
|------------|----------|-------------|----------------------------------------|-------------------------------------|
| id         | string   | Sim         | "12345"                                |                                     |
| nome       | string   | Sim         | "Camiseta Lisa Masculina"              |                                     |
| marca      | string   | Não         | "Marca"                                |                                     |
| categoria  | string   | Não         | "Roupas > Camiseta"                    |                                     |
| descricao  | string   | Não         | "Camiseta básica 100% algodão"         |                                     |
| extra      | string   | Não         | "Produto sazonal para campanha de verão" |                      |
| variantes  | array de `Variante` | Sim | —                                    | Lista de variantes do produto       |

---

### Variante

| Campo         | Tipo    | Obrigatório | Exemplo                                 | Descrição |
|---------------|---------|-------------|-----------------------------------------|-----------|
| id            | string  | Sim         | "12345-AZ-P"                             |           |
| nome          | string  | Não         | "Camiseta Lisa Azul - P"                 |           |
| ean           | string | Não | "7890000000001"                         |           |
| imagens       | array de string (URI) | Não | ["https://cdn.empresa.com/imgs/12345-AZ1.jpg"] |           |
| atributos     | objeto chave-valor | Não | { cor: "Azul", tamanho: "P" }           |           |
| dimensoes     | objeto | Não | ver abaixo | Peso e medidas da variante |
| dados_extras  | objeto chave-valor | Não | { material: "algodão", linha: "básicos verão" } |           |
| extra         | string  | Não         | "Estoque limitado apenas para lojas físicas" | Campo opcional |

#### Dimensões

| Campo           | Tipo   | Exemplo |
|-----------------|--------|---------|
| peso_gramas     | number | 200     |
| altura_cm       | number | 2       |
| largura_cm      | number | 25      |
| comprimento_cm  | number | 35      |

---

## Exemplo:

```json
{
  "id": "12345",
  "nome": "Camiseta Lisa Masculina",
  "marca": "Marca",
  "categoria": "Roupas > Camiseta",
  "descricao": "Camiseta básica 100% algodão",
  "extra": "Produto sazonal para campanha de verão",
  "variantes": [
    {
      "id": "12345-AZ-P",
      "nome": "Camiseta Lisa Azul - P",
      "ean": "7890000000001",
      "imagens": [
        "https://cdn.empresa.com/imgs/12345-AZ1.jpg",
        "https://cdn.empresa.com/imgs/12345-AZ2.jpg"
      ],
      "atributos": {
        "cor": "Azul",
        "tamanho": "P"
      },
      "dimensoes": {
        "peso_gramas": 200,
        "altura_cm": 2,
        "largura_cm": 25,
        "comprimento_cm": 35
      },
      "dados_extras": {
        "material": "algodão",
        "linha": "básicos verão"
      },
      "extra": "Estoque limitado apenas para lojas físicas"
    }
  ]
}
```
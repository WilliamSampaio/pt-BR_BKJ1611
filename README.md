# 📖 Bíblia King James Fiel 1611 em JSON

> **8** Este livro da lei não se apartará de tua boca; mas nele meditarás dia e noite, a fim de que possas observar e fazer de acordo com tudo o que nele está escrito, porque então farás próspero o teu caminho, e serás bem-sucedido.
>
> **9** Não tenho eu te ordenado? Sê forte e de boa coragem; não temas, tampouco fiques desanimado, pois o SENHOR teu Deus é contigo, por onde quer que fores.
>
> — **Josué 1:8-9** (BKJ 1611)

Os 66 livros da **Bíblia King James Fiel 1611 (BKJ 1611)** em português, em arquivos JSON simples de usar em
aplicativos, sites e estudos.

**1.189 capítulos · 31.102 versículos**

📚 Procurando a outra tradução? Veja a **[Bíblia Almeida Corrigida Fiel (ACF)](https://github.com/WilliamSampaio/pt-BR_ACF)**, no mesmo formato.

🌍 Este repositório faz parte do **[Holy Dataset](https://github.com/WilliamSampaio/holy-dataset/blob/master/README.pt-BR.md)**, que reúne todas as traduções. Contribuições são bem-vindas!

## 🚀 Comece aqui

1. **[Baixe o arquivo pt-BR_BKJ1611.zip](https://github.com/WilliamSampaio/pt-BR_BKJ1611/raw/master/pt-BR_BKJ1611.zip)**, com a Bíblia inteira.
2. Extraia. Os arquivos ficam na pasta `data/`.
3. Abra o capítulo que quiser: João 3, por exemplo, é `data/43_3.json`.

Para usar um só capítulo, nem precisa baixar tudo:

```
https://raw.githubusercontent.com/WilliamSampaio/pt-BR_BKJ1611/master/data/43_3.json
```

## 🗂️ Como os arquivos funcionam

Cada capítulo é um arquivo chamado `LIVRO_CAPÍTULO.json`. O livro tem sempre dois dígitos, de `01`
(Gênesis) a `66` (Apocalipse).

| Arquivo | Conteúdo |
|---|---|
| `data/00.json` | Índice: nome e quantidade de capítulos de cada livro |
| `data/01_1.json` | Gênesis 1 |
| `data/19_23.json` | Salmos 23 |
| `data/66_22.json` | Apocalipse 22 |

Dentro de cada capítulo, `verses` traz os versículos em ordem:

```json
{
  "book": "João",
  "chapter": 3,
  "verses": ["Havia entre os fariseus um homem chamado Nicodemos, um governante dos judeus;", "..."]
}
```

A lista começa em zero, então o versículo 16 é `verses[15]`.

Os títulos dos Salmos, como "Salmo de Davi", não estão incluídos.

> [!NOTE]
> A BKJ 1611 tem 4 versículos a menos que a [ACF](https://github.com/WilliamSampaio/pt-BR_ACF), mas não é
> texto faltando: a divisão dos versículos é que muda no fim de Juízes 5, 1 Samuel 20 e 3 João, e em
> 1 Reis 22. Ao comparar as duas, atenção a 1 Reis 22: do versículo 45 da ACF em diante, o
> correspondente na BKJ tem um número a menos (o 45 da ACF é o 44 da BKJ).

<details>
<summary><strong>Ver o número de cada livro</strong></summary>

| Nº | Livro | Nº | Livro | Nº | Livro |
|---|---|---|---|---|---|
| 01 | Gênesis | 23 | Isaías | 45 | Romanos |
| 02 | Êxodo | 24 | Jeremias | 46 | 1 Coríntios |
| 03 | Levítico | 25 | Lamentações | 47 | 2 Coríntios |
| 04 | Números | 26 | Ezequiel | 48 | Gálatas |
| 05 | Deuteronômio | 27 | Daniel | 49 | Efésios |
| 06 | Josué | 28 | Oséias | 50 | Filipenses |
| 07 | Juízes | 29 | Joel | 51 | Colossenses |
| 08 | Rute | 30 | Amós | 52 | 1 Tessalonicenses |
| 09 | 1 Samuel | 31 | Obadias | 53 | 2 Tessalonicenses |
| 10 | 2 Samuel | 32 | Jonas | 54 | 1 Timóteo |
| 11 | 1 Reis | 33 | Miquéias | 55 | 2 Timóteo |
| 12 | 2 Reis | 34 | Naum | 56 | Tito |
| 13 | 1 Crônicas | 35 | Habacuque | 57 | Filemom |
| 14 | 2 Crônicas | 36 | Sofonias | 58 | Hebreus |
| 15 | Esdras | 37 | Ageu | 59 | Tiago |
| 16 | Neemias | 38 | Zacarias | 60 | 1 Pedro |
| 17 | Ester | 39 | Malaquias | 61 | 2 Pedro |
| 18 | Jó | 40 | Mateus | 62 | 1 João |
| 19 | Salmos | 41 | Marcos | 63 | 2 João |
| 20 | Provérbios | 42 | Lucas | 64 | 3 João |
| 21 | Eclesiastes | 43 | João | 65 | Judas |
| 22 | Cantares de Salomão | 44 | Atos dos Apóstolos | 66 | Apocalipse |

</details>

## 💻 Exemplos

Os dois mostram João 3:16.

**Python**, na pasta que contém `data/`:

```python
import json
import re

with open('data/43_3.json', encoding='utf-8') as arquivo:
    capitulo = json.load(arquivo)

versiculo = capitulo['verses'][15]
print(re.sub(r'<[^>]+>', '', versiculo))  # remove a formatação
```

**JavaScript**, direto da internet:

```js
const url =
  'https://raw.githubusercontent.com/WilliamSampaio/pt-BR_BKJ1611/master/data/43_3.json';

fetch(url)
  .then((resposta) => resposta.json())
  .then(({ verses }) => console.log(verses[15].replace(/<[^>]+>/g, '')));
```

## ✨ Formatação do texto

A única marcação é `<em>`, o itálico, que indica palavras acrescentadas pelos tradutores para dar
sentido à frase em português.

Quer só o texto puro? Remova as tags, como nos exemplos acima.

## 🔎 Encontrou um erro?

[Abra uma issue](https://github.com/WilliamSampaio/pt-BR_BKJ1611/issues) com a referência (por exemplo, "João 3:16"), como o texto está e como
deveria estar. Se puder, diga em qual edição você conferiu.

Para verificar os arquivos depois de uma alteração, use Python 3.12 ou mais recente, sem instalar mais nada:

```sh
python -m unittest
```

## ⚖️ Direitos autorais

Este é um projeto independente, sem vínculo com a editora. O site oficial da BKJ 1611, da
**BV Books**, declara todos os direitos reservados. Antes de publicar ou distribuir o texto, peça
autorização pela [página de contato](https://bkjfiel.com.br/contato/).

O texto foi extraído de [bkjfiel.com.br](https://bkjfiel.com.br/) em 2024 e atualizado com a
revisão do site consultada em 08/12/2026, com correções pontuais.

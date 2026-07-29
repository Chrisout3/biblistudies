# BibliStudies — App de Estudos Bíblicos (pt-BR)

App de estudo bíblico de **arquivo único** (HTML+JS, sem dependências). Cada texto é um
**módulo** que abre em dois modos:

- **📖 Estudo** — percorre a passagem *ponto a ponto* pelo **método indutivo**
  (Observar → Interpretar → Aplicar), com palavra no original (grego), referências
  cruzadas, pergunta de reflexão e anotações. Progresso e notas ficam salvos no navegador.
- **⚖ Julgamento** — modela a passagem como *estrutura de decisão* (motor portado de
  [BolongTang/Romans](https://github.com/BolongTang/Romans)): justiça, hipocrisia, fé/obras.

O modo Estudo é baseado nos padrões dos melhores apps: método indutivo (superior ao SOAP
por incluir a etapa de interpretação), estudo de palavra no original (Blue Letter Bible),
trilha em seções com progresso (planos do YouVersion) e anotações (Logos).

## Como rodar

Arquivo único, sem instalação:

- **Local:** abra `index.html` no navegador.
- **Publicar:** suba `index.html` em GitHub Pages, Netlify, Vercel, etc.
- **Preview instantâneo:** o Artifact publicado (link gerado na conversa).

> `artifact.html` é uma cópia sem o invólucro `<html>/<head>/<body>`, usada só para o
> preview do Artifact. **O arquivo que você mantém e edita é o `index.html`.** Para
> regenerar o `artifact.html` depois de editar, veja o script no fim deste README.

## O que já existe

| Módulo | Estudo (ponto a ponto) | Julgamento |
|---|---|---|
| **Sermão do Monte** (Mt 5–7) | ✅ 20 seções (Bem-aventuranças → as duas casas) | ✅ justiça do coração |
| **Ageu** (livro completo) | ✅ 10 seções (todo o livro, cap. 1–2) | — (livro só de estudo) |
| **Romanos 2** | em breve | ✅ justo / hipócrita |
| **Tiago 2** | em breve | ✅ fé viva/morta |

**Módulos "livro" (só estudo):** um módulo sem a função `avaliar()` é tratado como livro
de estudo — a aba Julgamento simplesmente não aparece, e o card mostra "📖 Livro · estudo
completo". É assim que Ageu foi adicionado; use o mesmo padrão para os próximos livros.

As seções de estudo que tocam o motor (ira, olhar cobiçoso, frutos) têm um botão
**"Abrir no Julgamento"** que integra os dois modos.

## Estrutura do código (`index.html`, dentro do `<script>`)

1. **Motor de julgamento** — `ACOES`, `Pessoa`, `DECALOGO`, `violacoes()`.
2. **`SERMAO`** — o conteúdo do estudo do Sermão do Monte (contexto + `secoes[]`).
3. **`MODULOS`** — um objeto por texto: metadados, `estudo` (opcional) e `avaliar()`.
4. **`store`** — progresso e notas via `localStorage`.
5. **Render/navegação** — `home → modulo (abas) → secao`.

## Adicionar uma SEÇÃO de estudo

Acrescente um objeto ao array `SERMAO.secoes` (ou ao `estudo.secoes` de outro módulo):

```js
{
  id:'s21', ref:'Mateus 8:1-4', titulo:'A cura do leproso', tema:'Uma frase-resumo.',
  texto:[ {n:'8:2', t:'Senhor, se quiseres, podes tornar-me limpo.'} ],
  observar:'O que o texto diz...',
  interpretar:'O que significa (contexto, palavra-chave)...',
  original:{ palavra:'καθαρίζω (katharízō)', sentido:'purificar...' }, // ou null
  aplicar:'O que muda na minha vida...',
  pergunta:'Pergunta de reflexão para as anotações.',
  referencias:[ {ref:'Lv 13:45-46', t:'...'} ],
  julgamento:{ acao:'obraMisericordia', nota:'texto do atalho' } // ou null
}
```

## Adicionar um MÓDULO novo (texto inteiro)

Acrescente ao objeto `MODULOS`. Se `estudo` for `null`, o módulo abre só no Julgamento:

```js
MODULOS.galatas5 = {
  id:'galatas5', badge:'✵', titulo:'Gálatas 5', referencia:'Gálatas 5:16-26',
  resumo:'Carne e Espírito.',
  estudo:{ contexto:'...', secoes:[ /* como acima */ ] }, // ou null
  tituloJulg:'Gálatas 5 — Carne e Espírito',
  epigrafe:{ texto:'Andai no Espírito...', ref:'Gl 5:16' },
  parametros:[ {chave:'noEspirito', nome:'Anda no Espírito'} ],
  avaliar(p){ /* leia p.registro/p.conheceLei/p.temFe */
    return { status:[{chave,rotulo,valor,classe,detalhe}], relatorio, citacoes:[{ref,texto}] };
  },
  cenarios:[ {nome, desc, nomePessoa, conheceLei, temFe, acoes:['chaveAcao']} ],
};
```

`classe` aceita `good | bad | warn | neutral`. Home, abas, comparação e cenários passam a
incluir o módulo automaticamente. Precisa de uma ação nova? Adicione-a antes em `ACOES`.

## Aba Carisma (quizzes do seminário)

A tela inicial tem uma seção **Carisma · Seminário Teológico** com quizzes de múltipla
escolha gerados a partir das apostilas das aulas (PDFs em `carisma/`). Cada quiz mostra
explicação e referência a cada resposta, calcula a pontuação e salva a melhor no navegador.

Já incluídos: **Autoridade do Crente** (Prof. Túlio Ramos), **Aliança de Sangue**
(Profª Priscila Borba) e **Direção Espiritual** (Carisma Global).

**Perguntas aleatórias a cada rodada (sem IA, offline):** ao iniciar, o app monta uma
rodada nova via `montarRodada()`, que (1) embaralha a ordem das perguntas, (2) embaralha
as alternativas de cada uma, e (3) sorteia um subconjunto de `tamanhoRodada` (padrão 8).
Além das perguntas curadas, ele **gera perguntas Verdadeiro/Falso** a partir de um
`bancoFatos` — cada fato tem a versão certa (`v`) e uma distorcida (`f`), e o app sorteia
qual mostrar. Assim cada tentativa é diferente, mas sempre fiel à aula/PDF.

Para adicionar um quiz novo, acrescente ao objeto `CARISMA`:

```js
CARISMA.novaAula = {
  id:'novaAula', emoji:'🕊️', titulo:'Título da Aula', professor:'Prof. Fulano',
  referencia:'Apostila Carisma', resumo:'Frase curta.',
  contexto:'Parágrafo de abertura mostrado antes de iniciar.',
  tamanhoRodada:8,                       // quantas perguntas por rodada
  perguntas:[                            // perguntas curadas (múltipla escolha)
    { q:'Enunciado?', opcoes:['A','B','C','D'], correta:1,
      ref:'Jo 3:16', explicacao:'Por que a alternativa correta é a certa.' },
  ],
  bancoFatos:[                           // geram perguntas Verdadeiro/Falso automaticamente
    { v:'Afirmação verdadeira da aula.', f:'Versão distorcida (falsa).', ref:'Jo 3:16' },
  ]
};
```

> Gerar perguntas totalmente novas a partir do texto cru do PDF exigiria uma IA (API paga
> + internet). O `bancoFatos` é a alternativa offline: você escreve o fato uma vez (certo +
> errado) e o app gera variações V/F infinitamente.

Os PDFs originais das aulas ficam em `carisma/`. Para extrair o texto de um novo PDF e
gerar perguntas: `python3 -m pip install --user pypdf` e depois um script curto com
`from pypdf import PdfReader`.

## Testar sem navegador

```
node scratchpad/check.mjs   # sintaxe do script + lógica dos módulos + integridade do estudo
```

## Regenerar o preview (`artifact.html`) após editar

```
node -e 'const fs=require("fs");const h=fs.readFileSync("index.html","utf8");
const s=h.substring(h.indexOf("<style>"),h.indexOf("</style>")+8);
const b=h.substring(h.indexOf("<body>")+6,h.indexOf("</body>"));
fs.writeFileSync("artifact.html",s+"\n"+b);'
```

## Nota

Texto bíblico na tradição Almeida (ACF/ARC). Como o projeto original: *o código não prova
a leitura correta — apenas estrutura e estende o raciocínio, e facilita a discussão.*

# Missão Marketing

Jogo didático de fundamentos de marketing para a disciplina de Marketing Digital do curso Técnico Integrado em Multimídia.

O aluno é estagiário de uma agência digital e atende o **Açaí da Praça**, uma marca fictícia. Cada resposta certa traz seguidores novos para o cliente.

## Como funciona

- Cada partida tem 15 desafios, sorteados de um banco de 47 questões, e dura cerca de 20 minutos.
- O sorteio mantém a mesma quantidade de questões por tema e dá prioridade às que o aparelho ainda não mostrou.
- As alternativas são embaralhadas a cada partida.
- Toda resposta vem com uma explicação.
- Pontuação: 100 pontos por acerto, bônus de 20 pontos por acerto em sequência. A dica custa 30 pontos e elimina uma alternativa errada.
- No final aparecem o nível alcançado, o desempenho por tema, a revisão das questões e um **QR Code** com o resultado (nome, data, acertos, pontos e temas). O professor lê o código com a câmera do celular.

| Tema | Por partida | No banco |
|---|---|---|
| Conceitos | 2 | 6 |
| 4Ps | 5 | 16 |
| Público e persona | 3 | 10 |
| Posicionamento e marca | 3 | 9 |
| Análise e estratégia | 2 | 6 |

## Estrutura

```
index.html       página do jogo (layout, regras e lógica)
js/questoes.js   banco de questões
```

## Como rodar

Abra o `index.html` no navegador. Não precisa instalar nada, mas é preciso ter internet para carregar as fontes e a biblioteca do QR Code ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), via cdnjs).

### Publicar no GitHub Pages

1. Suba os arquivos para um repositório no GitHub.
2. Abra **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`.
4. Em alguns minutos, o jogo fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Como editar as questões

Abra `js/questoes.js`. Cada questão segue este formato:

```js
{t:'4Ps', q:'Enunciado da questão', o:['Alternativa A','Alternativa B','Alternativa C','Alternativa D'], a:0, x:'Explicação mostrada depois da resposta'}
```

- `t` é o tema e precisa ser um dos temas do `PLAN`, no `index.html`.
- `a` é a posição da alternativa correta, contando a partir de 0 (0 = primeira, 1 = segunda...).
- `ns:1` mantém as alternativas na ordem escrita. Use isso em listas fixas, como os 4Ps (`o:P4`), Verdadeiro/Falso (`o:VF`) e SWOT (`o:SW`).
- Questões de Verdadeiro/Falso não têm dica.

Para mudar quantas questões de cada tema entram por partida, edite o `PLAN` no `index.html`:

```js
const PLAN=[['Conceitos',2],['4Ps',5],['Público e persona',3],['Posicionamento e marca',3],['Análise e estratégia',2]];
```

Para criar um tema novo, adicione-o ao `PLAN` e escreva as questões em `js/questoes.js` usando exatamente o mesmo nome. Cada tema precisa ter, no banco, pelo menos tantas questões quantas o `PLAN` pede.

## Observações

- A lista de questões já vistas fica guardada no navegador (`localStorage`). Num computador compartilhado, a lista vale para todos que usam aquele navegador.
- Como o jogo roda inteiro no navegador, as respostas ficam no código-fonte. Para avaliações valendo nota, combine uma regra, por exemplo: só vale a primeira partida, mostrada pelo QR Code ao professor.

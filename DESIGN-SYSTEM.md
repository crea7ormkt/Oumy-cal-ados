# Oumy Calçados · Guia de design (Crea7or Design System)

## Identidade
Loja infantil do Brás: alegre, colorida, confiável. Cores do panfleto da loja. Fotos reais dos calçados sempre que existirem; ilustração só com o selo "Imagem ilustrativa".

## Tokens (CSS `:root`)
| Token | Valor | Uso |
|---|---|---|
| `--bg` | #fff4e4 | fundo da página |
| `--card` | #fffaf2 | cartões |
| `--ink` | #3f1670 | texto principal, títulos (12,4:1 no fundo) |
| `--ink2` | #6e4a9a | texto de apoio (6,2:1) |
| `--or` | #ff7a1a | laranja da marca (botão principal, destaques) |
| `--pk` | #ff2f9a | rosa da marca |
| `--bl` | #1f96f0 | azul da marca |
| `--gr` | #3fc43a | verde da marca |
| `--yl` | #ffc928 | amarelo da marca |
| `--ln` | #f1d9ba | linhas e bordas |
| `--on-bright` | #240a46 | **texto sobre cor viva** (laranja 6,7:1, rosa 5,1:1, azul 5,5:1, verde 7,6:1) |
| `--or-txt` | #a84200 | texto laranja sobre fundo claro (5,6:1) |
| `--pk-ac` | #db2884 | rosa com texto branco pequeno (4,5:1) |
| `--gn-ac` | #188038 | botão WhatsApp com texto branco (5,0:1) |

## Regras
1. **Texto branco nunca sobre laranja, rosa, azul ou verde vivos**: use `--on-bright`. Branco só sobre `--ink`, `--pk-ac` ou `--gn-ac`.
2. Texto laranja sobre fundo claro usa `--or-txt`, não `--or`.
3. Alvos de toque de 44 px no mínimo (menu, coração, links do rodapé, botões pequenos).
4. Títulos: Fredoka 600–700. Texto: Nunito 400–800. Corpo 17 px, linha 1,55.
5. Botão principal laranja com texto escuro; secundário branco com borda `--ink`; WhatsApp verde `--gn-ac`.
6. Movimento: tudo respeita `prefers-reduced-motion`. Pulso de botão com `box-shadow`, não `transform`.
7. Foco visível: contorno azul de 3 px em tudo que recebe teclado.
8. Medidas das fotos: produto 1,16:1 (largura:altura), foto da loja 1,25:1. O editor do painel recorta nessas proporções.

## Verificado (390 px, automático)
Contraste AA em todos os textos da loja (exceto os números gigantes decorativos 1, 2, 3 dos passos, marcados como decoração), alvos de toque ≥ 40 px nos controles, sem rolagem horizontal de 320 a 1440 px.

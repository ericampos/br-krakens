# BR Krakens: análise do projeto atual

> Arquivo analisado: `BR Krakens (3).html` (4,5 MB, 427 linhas)
> Data da análise: 03/12/2026
> Rodapé do site: "atualizado em 29/11/2026"

---

## 1. Resumo

O projeto é um **site de página única (SPA) num só arquivo HTML**, sem servidor, sem build e sem dependências externas. Tudo vai dentro do arquivo: CSS, JavaScript, dados dos peixes e **60 imagens JPEG em base64**.

Funciona bem como protótipo: o visual é caprichado, roda no celular, abre offline e dá para mandar pelo WhatsApp. O que trava a evolução é o formato: **dados, imagens e código estão misturados numa linha só**, então qualquer correção de um peixe exige editar um arquivo de 4,5 MB à mão.

| Item | Valor |
|---|---|
| Tamanho total | ~4,5 MB |
| Imagens embutidas (base64) | 60 (≈4,4 MB, **98% do arquivo**) |
| CSS | ~185 linhas (com regras sobrepostas e sobras) |
| JavaScript | ~200 linhas, ~28 KB, sem framework |
| Peixes cadastrados | 83 |
| Mapas | 8 |
| Spots de guerra | 20 (todos com foto) |
| Fotos de peixes | 31 de 76 nomes distintos (**45 sem foto**) |

---

## 2. Funcionalidades que já existem

### 2.1 Início (`#home`)
- Hero com título, texto explicativo, aviso "🚧 Site em construção" e imagem do clã.
- Botões de atalho para **Mapas de guerra** e **Meus peixes**.
- Grade "Explore todos os mapas": um card por mapa com capa, nº de spots e nº de peixes. Clicar leva direto ao mapa na aba de guerra.

### 2.2 Guia de peixes (`#guia`)
- Lista de todos os peixes agrupados por mapa, com miniatura, raridade e ícones ☀️/🌙.
- **Filtros:** busca por nome, mapa, raridade, período (dia/noite/24h), "disponíveis no mês", "já peguei / faltam".
- **Calendário de temporada:** 12 bolinhas (J F M A M J J A S O N D), verde = dentro, vermelho = fora, com destaque no mês de referência.
- **Navegação por mês** (‹ ›) com abas: Todos / Dentro / Fora / Entram / Saem, mostrando a contagem de cada uma.
- **Alertas** "Entram na temporada em X" e "Saem da temporada em X", com chips clicáveis.
- Bloco expansível com a **pontuação máxima fora de temporada** (Comum 357 / Raro 476 / Épico 595).
- Por peixe: checkbox **"Já peguei"** e campo **"Nível de engodo"**.
- Contador "X de 83 pegos".

### 2.3 Mapas de guerra (`#guerra`)
- Barra fixa com chips para pular para cada mapa.
- Duas visões: **Foto + peixes** (foto do spot e cards detalhados) ou **Só fotos** (galeria com legenda).
- Card do peixe: tipo de sombra (3 tamanhos), velocidade da sombra (3 níveis), tipo de minijogo (sem / barra fixa / barra móvel), selo "Fora de temporada · máx. N pts", calendário e nível de engodo.
- Lightbox para ampliar as fotos (fecha com clique ou Esc).

### 2.4 Perfil do jogador
- Modal "Quem é você?" pedindo nome e nível, salvo no `localStorage` (`brk_player`).
- O progresso fica em `localStorage` (`brk_prog`), com chave `"Mapa|Peixe"` → `{ok, lv}`.
- **Tudo fica só no aparelho.** Trocou de celular ou limpou o navegador, perdeu tudo.

---

## 3. Como o arquivo está organizado

```
<head>
  <style>  ~185 linhas de CSS
           - variáveis de cor (:root)
           - 3 fundos SVG enormes inline (t-home, t-guia, t-guerra), linhas 187-189
           - várias "camadas" de regras que se sobrescrevem (ver 5.3)
<body>
  #pm      modal de perfil
  header   marca + avatar
  nav      Início | Guia de peixes | Mapas de guerra
  #home / #guia / #guerra
  footer
  <script>
    COV  = { mapa: capa_base64 }               linha 225 (~97 KB)
    D    = { fish:[...], war:{...} }           linha 226 (~3,6 MB, fotos dos spots)
    IMG  = { nomeDoPeixe: foto_base64 }        linha 227 (~510 KB)
    OOS, RM, MN, constantes de mês
    render(), pass(), fishCard(), warView(), homeView(), seasonUI() ...
    ART  = paleta/silhuetas SVG por mapa (tileArt(), que hoje NÃO é usada)
```

### 3.1 Modelo de dados do peixe

```js
{
  "m":  "Paradise",          // mapa
  "n":  "Anchova",           // nome
  "r":  "Comum",             // raridade: Comum | Raro | Épico
  "d":  1, "nt": 1,          // aparece de dia / à noite
  "s":  [1,1,1,1,1,1,1,1,1,1,1,1], // temporada jan..dez (1 = dentro)
  "sh": [0,1,0,0,0],         // sombra: 5 tamanhos, exibidos agrupados em 3
  "sp": [1,0,0],             // velocidade da sombra: lenta / média / rápida
  "mg": 0                    // minijogo: 0 sem, 1 barra fixa, 2 barra móvel, null = sem dado
}
```

### 3.2 Modelo dos spots de guerra

```js
D.war = {
  "Paradise": [
    { "img": "data:image/jpeg;base64,...", "f": [0, 3, 5, 7] }, // índices em D.fish
    ...
  ]
}
```

Os spots apontam para os peixes **pelo índice do array**. Inserir ou remover um peixe no meio da lista quebra todos os spots silenciosamente. É o ponto mais frágil do modelo.

### 3.3 Pontos positivos do código
- JS puro, curto e legível, sem dependências.
- O DOM é montado com `textContent` e `createElement` (o helper `E()`), então **não há risco de XSS** com os dados.
- Salvamento no `localStorage` com *debounce* e `try/catch`.
- Responsivo, com `safe-area-inset` (notch do iPhone) e `prefers-reduced-motion`.
- Interface toda em português e com linguagem de jogador.

---

## 4. Situação dos dados

### 4.1 Distribuição

| Mapa | Peixes | Spots | Peixes em spot |
|---|---|---|---|
| Paradise | 11 | 3 | 12 (Xaréu gigante repetido em 2 spots) |
| Great Lakes | 12 | 2 | 8 (**4 fora de qualquer spot**) |
| Costa Rica | 12 | 3 | 12 |
| Alaska | 12 | 3 | 12 |
| Austrália | 12 | 3 | 12 |
| Escócia | 8 | 2 | 8 |
| Tailândia | 8 | 2 | 8 |
| Amazônia | 8 | 2 | 8 |

Raridade: 65 Comum, 15 Raro, 3 Épico (Arraia pelágica, Esturjão, Tambaqui).
Minijogo: 55 sem, 18 barra fixa, 6 barra móvel, 4 sem dado.

### 4.2 Lacunas e inconsistências a conferir

1. **45 peixes sem foto**, de Escócia, Tailândia, Amazônia e boa parte de Alaska, Austrália e Costa Rica. Aparecem com o placeholder 🐟.
2. **4 peixes de Great Lakes incompletos**: *Salmão rei, Perca amarela, Bass branco, Lampreia*. Estão sem sombra, sem velocidade e sem minijogo (`sh`/`mg` = `null`) e não pertencem a nenhum spot. Pode ser que estejam fora do pool de guerra; vale confirmar.
3. **Peixes com o mesmo nome em mapas diferentes e dados diferentes.** Pode ser correto (o jogo varia por mapa) ou erro de digitação:
   - **Xaréu gigante**: Paradise = *Comum*, sem minijogo; Austrália = *Raro*, barra móvel. ⚠️ Suspeito.
   - **Albacora**: Costa Rica = dia e noite, o ano todo; Austrália = só de dia, de abril a dezembro.
   - **Salmão-rosado**: Great Lakes o ano todo; Alaska fora de nov a jan.
   - **Salmão-prateado**: começa em maio (Great Lakes) ou em abril (Alaska).
   - **Truta marisca**: só à noite (Great Lakes) ou dia e noite (Escócia).
   - Peixe galo e Truta-arco-íris mudam só a sombra.
4. **A foto do peixe é indexada pelo nome** (`IMG[nome]`), então peixes homônimos dividem a mesma foto. Não é problema hoje, mas é preciso saber disso.
5. **47 de 83 peixes ficam o ano todo na temporada.** Correto para o jogo? Vale uma checada.

---

## 5. Problemas técnicos encontrados

### 5.1 Arquitetura / manutenção
- **Arquivo monolítico de 4,5 MB.** Imagens em base64 ocupam ~33% a mais que o arquivo binário, não entram em cache separado e deixam o arquivo impossível de editar ou comparar (o `diff` de uma linha de 3,6 MB não serve para nada).
- **Dados misturados com código.** Para corrigir a temporada de um peixe é preciso editar JS minificado à mão.
- **Spots ligados por índice** (ver 3.2).
- **Sem controle de versão.** O nome `BR Krakens (3).html` sugere que as versões circulam como cópias.
- **Data "atualizado em" fixa no HTML.**

### 5.2 Bugs e comportamentos inconsistentes
| # | Onde | Problema |
|---|---|---|
| 1 | `fishCard()` | O selo "Fora de temporada" usa o mês **atual** (`NOW`), mas o calendário e os filtros usam o **mês de referência** (`MSEL`). Navegando para outro mês, o selo continua refletindo hoje. |
| 2 | `MSEL` | O mês de referência começa como "daqui a 7 dias". Nos últimos dias do mês o site já abre no mês seguinte, sem explicar. Pode ser intencional, mas confunde. |
| 3 | Aviso `#info` | O HTML diz "ficam salvos **só na sua conta**", e o JS troca o texto para "**só neste aparelho**". Fica o texto do JS, mas a contradição precisa sair do HTML. |
| 4 | Peixe repetido em 2 spots | O Xaréu gigante aparece duas vezes em Paradise. Marcar "Já peguei" num card não atualiza o outro até a tela ser redesenhada. |
| 5 | `count()` | Conta qualquer chave salva com `ok:true`, inclusive de peixes renomeados ou removidos. O contador pode passar do total. |
| 6 | Visão "Só fotos" | A legenda mostra só os nomes, sem raridade nem temporada. |

### 5.3 Código morto e sobras de CSS
- **`ART` + `tileArt()`**: gerador de ilustração SVG por mapa que não é chamado em lugar nenhum (os cards usam as capas `COV`).
- **`.sugbox`, `#sown`, `#ss`, `#sm`, `.sgc`, `.sga`...**: estilos de uma **caixa de sugestões** que não existe no HTML nem no JS. Parece um recurso que foi removido ou ficou pela metade.
- **`@keyframes mvz`** e a classe `.mgb.mv`: animação da barra móvel que nunca é aplicada.
- **`.th` redefinida 4 vezes seguidas** (linhas ~57-60), e `.fc`, `.cr`, `.sg` e `h2.map` também, com `!important`. São camadas de ajustes empilhadas; dá para consolidar.
- `.card`, `.spot`, `.spot2`, `.ms i.now` (parte) e `.row .ms` são de layouts anteriores.

### 5.4 Acessibilidade e UX
- As miniaturas abrem o lightbox com `onclick` num `<img>`, que não funciona pelo teclado.
- A troca de abas não altera a URL: não dá para mandar o link direto de "Alaska, spot 2" e o botão voltar do celular sai do site.
- Não há busca sem acento ("salmao" não encontra "Salmão").
- O lightbox não tem botão de fechar visível (só toque fora ou Esc).

---

## 6. Proposta de evolução

### Fase 0: organizar a casa (sem mudar nada visível)
1. Criar um **repositório git** (GitHub) e versionar o projeto.
2. **Separar o arquivo** em:
   ```
   /index.html
   /css/style.css
   /js/app.js
   /data/peixes.json        ← um peixe por objeto, com "id" estável
   /data/mapas.json         ← mapas, capas, spots (referenciando peixes por id)
   /img/peixes/*.webp
   /img/spots/*.webp
   /img/mapas/*.webp
   ```
3. Extrair as 60 imagens do base64 para arquivos e converter para **WebP**. O tamanho total deve cair bastante e o carregamento passa a ser sob demanda (`loading="lazy"`).
4. Trocar as referências por índice por **IDs estáveis** (ex.: `"paradise-xareu-gigante"`).
5. Remover o código morto e consolidar o CSS.
6. Script simples de validação dos dados: campos obrigatórios, IDs dos spots existentes, peixes sem foto.

### Fase 1: publicar e corrigir
1. Hospedar de graça (**GitHub Pages**, Cloudflare Pages ou Netlify), com um link fixo para o clã.
2. Transformar em **PWA** (manifest + service worker): ícone na tela inicial do celular e funcionamento offline, como um app.
3. Corrigir os bugs da seção 5.2.
4. Rotas na URL (`#/guerra/alaska`) para compartilhar links diretos e o botão voltar funcionar.
5. Busca ignorando acentos.
6. Gerar a data de "atualizado em" automaticamente.

### Fase 2: completar e validar os dados
1. Mutirão de **fotos dos 45 peixes faltando** (dá para dividir por clã do conglomerado).
2. Conferir as inconsistências da seção 4.2, especialmente o Xaréu gigante.
3. Completar os 4 peixes de Great Lakes.
4. Avaliar campos novos: peso mín./máx., isca/engodo recomendado, pontuação base na temporada.

### Fase 3: recursos para o conglomerado (requer backend)
Hoje cada jogador só vê o próprio progresso. Com um backend leve (ex.: **Supabase** ou **Firebase**, ambos com plano gratuito), dá para ter:
- **Login simples** e progresso salvo na nuvem (não se perde ao trocar de celular).
- **Visão por clã** (os 6 clãs do BRK): quem já pegou cada peixe e quem tem o melhor nível de engodo para cada spot. Ajuda na escalação da guerra.
- **Painel de admin** para os líderes editarem peixes e spots sem mexer em código.
- **Caixa de sugestões/correções** dos membros (o CSS dela já existe).
- Notificação de "peixes que entram na temporada esta semana".

### Fase 4: opcionais
- Bot de Discord/WhatsApp que responde "quais peixes no spot 2 do Alaska?".
- Exportar e importar o progresso (backup em JSON) enquanto não houver backend.
- Modo comparação entre jogadores.

---

## 7. Perguntas para o time antes de começar

1. **Onde o site é usado hoje?** O arquivo é mandado pelo WhatsApp e aberto localmente, ou já está hospedado em algum lugar?
2. **Quem mantém os dados?** Uma pessoa só ou vários líderes? Isso define se vale um painel de admin.
3. **De onde vieram os dados** (temporadas, sombras, minijogos)? Se foram tirados do CloverSalad, vale **dar crédito** no site e confirmar que eles não se opõem.
4. **A visão compartilhada entre membros** (Fase 3) é desejada? Ela muda a arquitetura, então é bom decidir cedo.
5. As diferenças entre peixes homônimos (seção 4.2) são **reais no jogo** ou erro?
6. Qual é o nome do amigo ou desenvolvedor original, para manter o crédito e combinar o fluxo de trabalho no git?

---

## 8. Próximo passo sugerido

Começar pela **Fase 0**: separar o arquivo em `index.html` + `css` + `js` + `data/*.json` + `img/`, mantendo **exatamente o mesmo visual e comportamento**. É um passo seguro, fácil de conferir lado a lado com o original e que destrava todo o resto.

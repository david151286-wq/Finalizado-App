# App PIPQ

PWA da Primeira Igreja Presbiteriana em Queimados: Bíblia (ARA/NAA), Hinário, Estudo e Igreja. Passo a passo de publicação e instalação: `LEIA-ME.md`.

## Atualizações frequentes (sem mexer no código)
- **Avisos e agenda:** edite `data/igreja.js` (há exemplos nos comentários) e publique de novo.
- **PIX, telefone, endereço, horários:** bloco `EDITE AQUI` no `index.html` (`pix` é o que aparece na tela; `pixcopia` é o que vai para a área de transferência, só com números).
- **Mudou `index.html`, dados, fontes ou ícones?** Aumente a versão em `sw.js` (hoje `pipq-v19`). O `data/igreja.js` não precisa: é buscado sempre que há internet.

## Configurações e área restrita
Engrenagem no topo: tema, instalação, backup e Sobre. Em Configurações há o link discreto "Acesso restrito" para administrar agenda e avisos pelo Firebase. Passo a passo: `FIREBASE.md`.

## Uso offline
A instalação do service worker baixa tudo de uma vez (Bíblias, hinário, estudo, fontes e ícones, cerca de 9 MB) e só ativa se todos os arquivos chegarem. Se você adicionar ou remover arquivos de `data/`, atualize as listas `SHELL` e `DATA` no `sw.js`. Em Configurações, o botão "Verificar uso offline" confere e baixa o que faltar.

## História do Presbiterianismo
Capítulos e fontes em `data/historia.js` (aba Estudo > História e governo da Igreja). Para corrigir ou ampliar um texto, edite esse arquivo e aumente a versão no `sw.js`.

## Ícones e instalação
Os ícones (`icons/`) usam a arte do logo com fundo azul: `icon-192`, `icon-512` e `apple-touch-icon` mostram a imagem inteira; `icon-maskable-512` tem o logo reduzido dentro da zona segura, para o Android recortar em círculo ou quadrado sem cortar o desenho. `favicon.png` e `logo-mark.png` (cabeçalho) continuam transparentes. O botão de download no topo leva ao cartão "Aplicativo" em Configurações e some quando o app já está instalado.

## Agenda e avisos: três jeitos
1. **Google Planilhas** (mais fácil): `PLANILHA.md` e `modelo-agenda.csv`. Cole o link publicado em `sheet:` no `index.html`.
2. **Firebase** (login dentro do app): `FIREBASE.md`.
3. **Arquivo** `data/igreja.js` (manual).
Se `sheet` estiver preenchido, ele tem prioridade sobre o Firebase.

## Acabamento
Versículo do dia na tela inicial (lista `VD` no `index.html`, 26 referências em rodízio diário), animações suaves, sombras e foco visível; respeita "reduzir movimento" do celular.

## Cores
O padrão é azul; em Configurações > Cor do aplicativo dá para trocar para verde ou preto. As cores ficam nas variáveis do início do CSS (`--pine`, `--h1`, `--h2`...).

## Leitura
O zoom por pinça foi desativado; o tamanho da letra (Bíblia, Hinário, Estudo) é ajustado em Configurações. Ao selecionar versículos abre o menu inferior: cores de destaque, Salvar, Anotação, Copiar, Compartilhar, WhatsApp, Imagem e Comparar (ARA × NAA).

## Novidades da versão 6
Marcadores de versículos (toque nos versículos > Marcar; lista em Bíblia), busca dentro da Confissão de Fé, avisos e agenda, e backup de favoritos/marcadores na aba Igreja. Na aba Estudo há a Constituição da IPB (`data/constituicao.js`), transcrita de uma cópia não oficial: confira com a versão vigente. O Manual Presbiteriano 2026 não está no app (direitos autorais).

# App PIPQ

PWA da Primeira Igreja Presbiteriana em Queimados: Bíblia (ARA/NAA), Hinário, Estudo e Igreja. Passo a passo de publicação e instalação: `LEIA-ME.md`.

## Atualizações frequentes (sem mexer no código)
- **Avisos e agenda:** edite `data/igreja.js` (há exemplos nos comentários) e publique de novo.
- **PIX, telefone, endereço, horários:** bloco `EDITE AQUI` no `index.html` (`pix` é o que aparece na tela; `pixcopia` é o que vai para a área de transferência, só com números).
- **Mudou `index.html`, dados, fontes ou ícones?** Aumente a versão em `sw.js` (hoje `pipq-v11`). O `data/igreja.js` não precisa: é buscado sempre que há internet.

## Configurações e área restrita
Engrenagem no topo: tema, instalação, backup e Sobre. Em Configurações há o link discreto "Acesso restrito" para administrar agenda e avisos pelo Firebase. Passo a passo: `FIREBASE.md`.

## Leitura
O zoom por pinça foi desativado; o tamanho da letra (Bíblia, Hinário, Estudo) é ajustado em Configurações. Ao selecionar versículos aparecem Copiar, WhatsApp e Marcar.

## Novidades da versão 6
Marcadores de versículos (toque nos versículos > Marcar; lista em Bíblia), busca dentro da Confissão de Fé, avisos e agenda, e backup de favoritos/marcadores na aba Igreja. Na aba Estudo há a Constituição da IPB (`data/constituicao.js`), transcrita de uma cópia não oficial: confira com a versão vigente. O Manual Presbiteriano 2026 não está no app (direitos autorais).

# Agenda e avisos pelo Google Planilhas (sem Firebase)

O app lê uma planilha publicada na web. Quem tem acesso de edição à planilha atualiza a agenda pelo celular ou computador, sem programar e sem senha dentro do app.

## 1. Criar a planilha
1. Em sheets.google.com, crie uma planilha (ou importe `modelo-agenda.csv`: Arquivo > Importar > Enviar).
2. A primeira linha precisa ter exatamente estes títulos: `tipo`, `data`, `titulo`, `texto`.
3. Preencha uma linha por item:
   - `tipo` = `agenda` (evento: use `data` e `titulo`) ou `aviso` (use `titulo`, `texto` e, se quiser, `data`).
   - Dica: na coluna `data`, use Formatar > Número > **Texto simples**, para o Google não converter "Sáb 20/12 18h" em data.
4. Para tirar um item, apague a linha.

## 2. Publicar na web
1. **Arquivo > Compartilhar > Publicar na Web**.
2. Em vez de "Documento inteiro", escolha a **aba** da planilha e, no segundo seletor, **Valores separados por vírgula (.csv)**.
3. Clique em **Publicar** e copie o link (termina em `output=csv`). Deixe marcado "Republicar automaticamente quando houver alterações".

## 3. Ligar ao app
No `index.html`, bloco EDITE AQUI, cole o link: `sheet:"https://docs.google.com/spreadsheets/d/e/....../pub?output=csv",`. Aumente a versão no `sw.js` e publique o app uma vez.

## Quem pode editar
Botão **Compartilhar** da planilha > adicione os e-mails como **Editor**. Quem só tem o link publicado consegue ler, não editar.

## Cuidados
- Tudo que está na aba publicada fica legível por quem tiver o link: não coloque dados pessoais.
- As mudanças levam alguns minutos para chegar ao link publicado e aparecem no celular ao abrir o app com internet. Sem internet, vale o último conteúdo guardado.
- Se o app mostrar "Nenhum evento", confira os títulos da primeira linha e se o link é o da aba certa, em formato CSV.
- `sheet` preenchido tem prioridade sobre o Firebase.

# Administração do app pelo Firebase (passo a passo)

## Como funciona
- O app guarda a agenda e os avisos em **um único documento** do Firestore: coleção `igreja`, documento `conteudo`, campo `json` (texto).
- Qualquer pessoa **lê** (é como o app mostra a agenda). Só o(s) administrador(es) **gravam**, e quem decide isso são as **regras** do Firestore, não o app.
- O app conversa com o Firebase pela API REST: não há biblioteca para instalar. O último conteúdo fica guardado no aparelho, então a agenda aparece mesmo offline.
- O plano gratuito (Spark) basta para uma igreja: o app lê 1 documento por abertura.

## 1. Criar o projeto
1. Acesse console.firebase.google.com com uma conta Google da igreja (de preferência uma conta que não mude com o tempo).
2. **Adicionar projeto** > nome (ex.: `pipq-app`) > pode desligar o Google Analytics > **Criar projeto**.

## 2. Firestore (banco de dados)
1. Menu **Criar > Firestore Database > Criar banco de dados**.
2. Escolha **modo de produção** e a região **southamerica-east1 (São Paulo)**. A região não muda depois.

## 3. Login do administrador
1. Menu **Criar > Authentication > Vamos começar > E-mail/senha > Ativar > Salvar**.
2. Aba **Usuários > Adicionar usuário**: e-mail e senha forte. Cada pessoa que administra precisa do seu próprio usuário.
3. Copie o **UID** de cada usuário (coluna "UID do usuário").

## 4. Regras de segurança
1. **Firestore > aba Regras**, apague tudo e cole o conteúdo de `firebase-regras.txt`.
2. Troque `COLE_AQUI_O_UID_DO_ADMINISTRADOR` pelo UID. Para vários administradores: `["UID1","UID2"]`.
3. Clique em **Publicar**. Não publique em "modo de teste": ele deixa qualquer pessoa gravar.

## 5. Ligar o app ao projeto
1. **Configurações do projeto** (engrenagem) > **Geral** > **Seus apps** > ícone **</>** (Web) > apelido qualquer > **Registrar app** (sem Hosting).
2. Copie `apiKey` e `projectId`.
3. No `index.html`, bloco EDITE AQUI, preencha: `fb:{apiKey:"AIza...",projectId:"pipq-app"}`.
4. Aumente a versão do cache no `sw.js` e publique o app de novo.
5. No Google Cloud (APIs e serviços > Credenciais), abra a chave de API e restrinja por **referenciador HTTP** ao endereço do seu site. A chave não é segredo, mas assim ninguém a usa em outro lugar.

## 6. Usar
Configurações (engrenagem) > **Acesso restrito** > entrar > editar **Agenda** e **Avisos** > **Publicar no app**. O primeiro "Publicar" cria o documento sozinho. Os celulares recebem a novidade ao abrir o app com internet.

## Problemas comuns
- **"Firebase ainda não configurado"**: `apiKey` ou `projectId` vazios no `index.html`, ou o site não foi publicado de novo.
- **"E-mail ou senha incorretos"**: confira o usuário em Authentication; teste a senha de novo.
- **"Sem permissão para publicar"**: o UID nas regras não é o do usuário que entrou, ou as regras não foram publicadas.
- **Publicou mas o celular não mudou**: abra o app com internet; sem conexão ele mostra o último conteúdo guardado.
- **Esqueceu a senha**: em Authentication, ao lado do usuário, **Redefinir senha**.

## Como ampliar (futuro)
Outros conteúdos (boletim, pedidos de oração, versículo do mês) seguem o mesmo padrão: um novo campo no mesmo documento e uma nova lista no editor da área restrita. Peça e eu incluo.

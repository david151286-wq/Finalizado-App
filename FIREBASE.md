# Firebase: agenda e avisos pelo app

O app lê e grava um único documento (`igreja/conteudo`) pela API REST do Firebase, sem instalar nada. Sem Firebase configurado, ele usa `data/igreja.js`.

1. Em console.firebase.google.com, crie um projeto e ative o **Firestore Database**.
2. Em **Authentication > Método de login**, ative **E-mail/senha** e crie o usuário administrador (Usuários > Adicionar usuário). Copie o **UID** dele.
3. Em **Firestore > Regras**, cole o conteúdo de `firebase-regras.txt`, trocando `COLE_AQUI_O_UID_DO_ADMINISTRADOR` pelo UID. Publique.
4. Em **Configurações do projeto > Seus apps**, registre um app Web e copie `apiKey` e `projectId`.
5. No `index.html`, preencha `fb:{apiKey:"...",projectId:"..."}` e publique o app de novo.
6. No Google Cloud (APIs e serviços > Credenciais), restrinja a chave de API ao domínio do seu site.

Uso: Configurações > "Acesso restrito" > entre com o e-mail e a senha > edite > **Publicar no app**. Os celulares recebem a novidade ao abrir o app com internet.

# Protótipo — Chatbot de Atendimento Copergás

Protótipo interativo (não homologado) do fluxo conversacional do futuro chatbot de
atendimento ao cliente da Copergás. Simula as interações via botões de resposta
rápida, no mesmo padrão de um widget de WhatsApp/site.

**Este protótipo não envia nem armazena nenhum dado real.** Todas as respostas
(fatura, boleto, protocolos, status) são simuladas em JavaScript, no navegador.
Não há backend, banco de dados ou integração com UNIGAS CLOUD, Hfex ou qualquer
outro sistema.

## Como visualizar

Depois de publicado no GitHub Pages (veja abaixo), basta acessar a URL gerada.
Não é preciso instalar nada — é uma única página HTML.

Para rodar localmente sem publicar: baixe o arquivo `index.html` e abra direto
no navegador (duplo clique), ou sirva a pasta com qualquer servidor estático,
por exemplo:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## Estrutura deste repositório

```
.
├── index.html     ← o protótipo em si (HTML + CSS + JS, tudo embutido)
├── .nojekyll      ← desativa o processamento Jekyll do GitHub Pages (recomendado)
└── README.md      ← este arquivo
```

## Como publicar no GitHub Pages

### Opção A — pelo site do GitHub, sem usar linha de comando

1. Acesse [github.com](https://github.com) e crie um repositório novo (botão **New**),
   por exemplo `chatbot-copergas-prototipo`. Marque como **Private** se não quiser
   que fique público, ou **Public** se não houver problema (o protótipo não tem
   dado real).
2. Na tela do repositório recém-criado, clique em **uploading an existing file**.
3. Arraste os três arquivos deste pacote (`index.html`, `.nojekyll`, `README.md`)
   para a área de upload e clique em **Commit changes**.
4. Vá em **Settings → Pages** (menu lateral esquerdo).
5. Em **Source**, selecione **Deploy from a branch**, escolha a branch `main`
   e a pasta `/ (root)`. Clique em **Save**.
6. Aguarde 1–2 minutos. O GitHub mostrará a URL pública, algo como:
   `https://SEU_USUARIO.github.io/chatbot-copergas-prototipo/`
7. Essa é a URL que você pode compartilhar para testes.

> Nota: se o repositório for **Private**, o GitHub Pages também pode ficar
> restrito dependendo do seu plano de conta — nesse caso a URL só abre para
> quem tiver acesso ao repositório logado no GitHub. Para testes amplos com
> pessoas fora da organização, o mais simples é deixar o repositório público
> (o conteúdo não é sensível, é só o protótipo estático).

### Opção B — usando Git na linha de comando

```bash
# dentro da pasta com os 3 arquivos deste pacote
git init
git add .
git commit -m "Protótipo v0.2 - chatbot Copergás"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/chatbot-copergas-prototipo.git
git push -u origin main
```

Depois é só repetir os passos 4–6 da Opção A (Settings → Pages → branch `main`
→ Save).

## Atualizando o protótipo depois de publicado

Qualquer novo `index.html` que você enviar (upload manual ou `git push`) atualiza
a página publicada automaticamente em 1–2 minutos, sem precisar refazer a
configuração do Pages.

## Próximos passos sugeridos

- Colher feedback da equipe/gestão sobre os fluxos simulados aqui
- Ajustar o documento de especificação (`Especificacao_Chatbot_Copergas.docx`)
  conforme o feedback, mantendo os dois artefatos sincronizados
- Quando a integração real (WhatsApp Business Platform + UNIGAS CLOUD + Hfex)
  estiver em desenvolvimento, este protótipo deixa de ser necessário — ele serve
  apenas para validação de UX e regras de negócio antes da construção real

# AKIRAS-DEVX
DEV-CLI-IDE
Aqui está o resumo de como seria o seu programa, juntando tudo que conversamos:
Visão geral
Um app desktop (estilo Void/OpenCode) com interface de chat que de fato executa comandos no Windows — não só sugere.
Arquitetura (3 camadas)
1. Interface (Renderer / HTML+JS)

Tela de chat: campo de texto, histórico de mensagens, exibição de resultados de comandos
Sem acesso direto ao sistema — só manda pedidos pra camada de baixo

2. Ponte segura (Preload.js)

Único canal permitido entre a interface e o sistema
Expõe uma função tipo window.agenteAPI.runCommand(cmd) via contextBridge

3. Backend real (Main process / Node)

Recebe a mensagem do usuário
Chama a API da Groq com a lista de tools (ex: run_command)
Se a Groq responder pedindo a ferramenta, executa de verdade com child_process.exec()
Manda o resultado de volta pra Groq → ela decide o próximo passo → repete até a tarefa terminar
Devolve a resposta final pra interface mostrar

Empacotamento

Node.js = motor que roda tudo
npm = instala as dependências (electron, groq-sdk)
Electron = embala a interface HTML/JS como app desktop de verdade, com janela própria

Fluxo de uma tarefa (exemplo: "crie um arquivo teste.py e rode ele")
Usuário digita no chat
      ↓
Renderer manda pro Main process
      ↓
Main process chama Groq (com tools habilitadas)
      ↓
Groq responde: "quero chamar run_command('echo print(1) > teste.py')"
      ↓
Main process executa de verdade via child_process
      ↓
Resultado volta pra Groq
      ↓
Groq responde: "quero chamar run_command('python teste.py')"
      ↓
Main process executa de novo
      ↓
Groq recebe a saída, escreve resposta final em texto
      ↓
Interface mostra a resposta + o que foi executado
Arquivos-chave do projeto
ArquivoFunçãomain.jsprocesso principal — chama Groq, executa comandospreload.jsponte segura entre interface e sistemaindex.htmlchat visualpackage.jsondependências (electron, groq-sdk)
Já te entreguei o código de exemplo pra main.js/preload.js (Electron) e o loop completo do agente (Python, adaptável pro Node). Quer que eu monte agora o package.json e junte tudo isso num projeto funcional pronto pra rodar com npx electron .?

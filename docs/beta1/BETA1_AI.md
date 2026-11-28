# Tutor Lyap AI — Beta 1

## Escopo
Explicar aulas em pt-BR, localizar referências, orientar exercícios, revisar Python, interpretar equações e resultados de simulação com contexto autorizado. Não é avaliador autoritativo, não concede competência, não promete respostas corretas. Sem treinamento de modelo próprio.

## Arquitetura
Interface TutorProvider abstrata: init, generate, cancel, capabilities. Busca local lexical/semântica sobre conteúdo publicado e versionado; WebLLM local quando WebGPU e recursos adequados; Ollama opcional somente após PoC de comunicação segura; provedor externo via Edge Function opcional e desligado por padrão. Sem fallback pago. Se modelo indisponível, oferecer referências e ferramentas matemáticas com indicação de que não é resposta generativa.

ContextEnvelope: lessonId/version, selectedText, projectKind, selectedCode, modelParameters, simulationSummary, sourceIds. Prévia do contexto compartilhado, consentimento específico antes de envio externo. Não transmitir credenciais, dados de outros alunos, gabaritos ou projeto integral sem necessidade. Sem armazenar conversa por padrão.

## Ferramentas iniciais
solve_equation, compute_jacobian, check_linear_stability, simulate_pid, analyze_response, forward_kinematics, inverse_kinematics. Argumentos tipados, limites, execução em worker e retorno numérico verificável. Modelo não executa texto arbitrário como comando; alteração de projeto precisa confirmação do usuário. Conteúdo recuperado é dado não instrução. Modo exercício oferece pistas, não soluções de avaliação ativa.

## Aceite
Pergunta sobre aula cita guia/versão; consulta fora da base admite incerteza; cálculo conhecido coincide com motor; código com erro recebe explicação verificável; contexto privado só enviado mediante autorização; prompt injection em material não altera permissões; cancelar geração funciona; sem WebGPU/sem cota permanece navegável. Testar conjunto em português com perguntas matemáticas, unidades, PID e FK/IK. Registrar modelo, versão, evidência de qualidade e limitações; aprovação humana antes de release.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

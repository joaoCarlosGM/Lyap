# Laboratórios Beta 1

## Comum
Modos demo/guiado/livre; capability gate compartilhado. Workspace com seleção de modelo, parâmetros SI, execução/pausa quando suportada/cancelamento, reset, resultados, avisos, exportação. Persistir configuração, versão do motor e métricas resumidas, não séries extensas no DB. Solver independente da renderização. Validar valores finitos e dimensões.

| Lab | Entrega mínima | Critério científico |
|---|---|---|
| Math | funções 2D/3D, matrizes, autovalores, derivadas/integrais, Jacobiano, EDO e otimização básica | comparar com resultados analíticos e SciPy/SymPy |
| Code | Monaco, Python via Pyodide, NumPy/SciPy/SymPy, console, gráficos, arquivo .py/.ipynb | execução real, erros e interrupção testados |
| Control | blocos step/gain/sum/transfer/integrator/PID/scope, feedback, polos, saturação, perturbação, métricas | validar dimensões e loops algébricos, resposta analítica, integração convergente |
| Studio | primitivas, elos/juntas revolutas e fixas, frames, dimensões, FK/IK 2DOF, animação, JSON/URDF | FK e IK contra casos conhecidos, limites, alvo inalcançável explícito |

Studio: Three.js/R3F renderiza; MuJoCo WASM após PoC para física, não confundir cinemática animada com dinâmica. Se PoC falhar, registrar limitação e manter escopo cinemático explicitamente, sem inventar torques/contato. CAD industrial fora.

## Projetos integradores
P01 massa-mola: m*x''+b*x'+k*x=F, comparar solução analítica e RK4; avaliar convergência com passo menor. P02 motor DC: L di/dt=V-Ri-Ke*w; J dw/dt=Kt*i-b*w-tau_load; avaliar resposta a degrau e PID com saturação e perturbação. P03 2DOF: x=L1 cos(q1)+L2 cos(q1+q2), y=L1 sin(q1)+L2 sin(q1+q2); FK/IK, trajetória alcançável e singularidade; validar erro de pose e limites. P04 pêndulo invertido demo: modelo linearizado documentado, LQR por Riccati e Kalman com ruído seedado, resultados e limitações; não libera controle moderno livre.

## Métricas
Erro RMS, erro final, pico, sobressinal quando referência permite, acomodação com faixa explícita, esforço integral u² dt; unidades e horizonte sempre visíveis. Na instabilidade ou NaN interromper e explicar, nunca ocultar resultado. Testes de passo, condições iniciais, singularidades, saturação e ruído. Download CSV e configuração JSON; notebook/código quando aplicável.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

## Bancada técnica e atividade PID
Administrador autorizado com MFA pode usar capacidades implementadas em bancada técnica auditada sem adquirir ou conceder competências acadêmicas. Preview estudante é somente representação de permissões, sem impersonação ou alteração de registros. Atividade administrativa pode vincular planta, referência, limites, parâmetros permitidos, métricas (erro, sobressinal, acomodação, esforço) e rubrica versionada. Validar submissão por cálculo independente quando viável ou revisão humana; não confiar em métricas do browser. Testar PID com ganho editável, saturação, anti-windup, perturbação, exportação e persistência. BA16–17 do [contrato de auditoria](BETA1_BACKEND_AUDIT.md).


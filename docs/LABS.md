# Laboratórios e tutor

| Ambiente | Escopo |
|---|---|
| Math | Funções, matrizes, cálculo simbólico, EDO, otimização, Lyapunov/SOS |
| Code | Monaco, Python/Pyodide, notebooks, console, testes; C++ após PoC |
| Electronics | Motor DC, ponte H, sensores, firmware e comunicação; validar simulador |
| Control | Diagramas, PID, Bode/Nyquist, espaço de estados, LQR/LQI, KF/EKF/UKF, CTC, MPC, robustez |
| Studio | Elos, juntas, massa/inércia/COM, sensores, atuadores, colisões, dinâmica e contato |
| Autonomy | Robôs móveis, planejamento, SLAM, ROS2 externo, drones e locomoção |
| Learning | Identificação, Koopman, SINDy, DeePC, RL e políticas |
| Research | Datasets, benchmarks, Monte Carlo, varreduras, sementes, relatórios, SIL/HIL opcional |
| Library | PDFs, códigos, notebooks e referências |
| Workspace | Projetos privados, versões e exportação |
| AI | Tutor contextual transversal |

Contratos: modelo físico versionado, unidades SI, frames explícitos, estados/entradas/saídas, parâmetros, solver, passo, seed, limites e resultados. Motor independente da UI. Editor de blocos verifica dimensão, tipos, ciclos algébricos e amostragem; testes com soluções analíticas e referências. Simulação 3D não substitui validação física. Biblioteca: massa-mola-amortecedor, motor DC, pêndulo invertido, Furuta, Acrobot, manipulador 2/6 DOF, robô diferencial, drone, quadrúpede, humanoide.

Desbloqueios exemplares: M002 matrizes, M004 EDO, M007 Python livre, M013 montagem, M016 IK, M018 dinâmica, M019 blocos, M022 PID, M025 MIMO, M027 LQR, M029 Kalman, M032 CTC, M033 impedância, M035 MPC, M043 identificação, M045 DeePC. Pré-requisitos completos ainda exigem revisão curricular.

## IA
Local WebLLM/WebGPU primeiro, Ollama opcional com configuração explícita, APIs gratuitas opcionais por Edge Function com quotas por usuário e limite global; sem fallback pago automático. RAG sobre materiais licenciados, versão e referências. Contexto autorizado: aula, código, equações, geometria estruturada, resultados e logs mínimos. Ferramentas tipadas: solve_equation, compute_jacobian, check_stability, compute_lqr, solve_riccati, simulate_pid, compute_dynamics, simulate_robot, compare_controllers, identify_system. Valide argumentos e resultados; execução isolada, sem acesso irrestrito a sistema/segredos, mudanças de projeto só por aprovação. Respostas sinalizam incerteza e citam guias. Testar português técnico e erros matemáticos. Modo local não implica hardware gratuito; treinamento pesado e ROS2 podem requerer infraestrutura externa.

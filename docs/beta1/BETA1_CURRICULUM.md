# Currículo Beta 1 — 18 módulos

Preservar ../CURRICULUM.md como catálogo completo de 96 módulos. Os 18 abaixo são o recorte de publicação planejado; os demais 78 ficam visíveis como planejados. Dependências abaixo são baseline proposta para revisão pedagógica, não DAG definitivo dos 96. Arestas entre módulos representam competências terminais, a decompor em IDs individuais antes de implementação.

| ID | Módulo | Requisitos | Ementa | Competência terminal | Capacidade | Evidência prática |
|---|---|---|---|---|---|---|
| M001 | Matemática fundamental | — | Funções, unidades, trigonometria, complexos, exponenciais/logaritmos | Interpretar gráficos e resolver relações | Plot de funções | Traçar senoide e identificar amplitude/frequência |
| M002 | Álgebra linear | M001 | Vetores, matrizes, bases, sistemas lineares, autovalores, SVD introdutória | Resolver Ax=b e interpretar transformação | Matrizes | Transformação 2D e autovalores |
| M003 | Cálculo diferencial e integral | M001 | Limites, derivadas, integrais, Taylor, gradiente e Jacobiano | Derivar velocidade e linearizar função | Cálculo simbólico | Derivar trajetória e integrar velocidade |
| M004 | Equações diferenciais | M002, M003 | EDOs de 1ª/2ª ordem, sistemas, equilíbrio e condições iniciais | Modelar e resolver EDO | Simulador EDO | Massa-mola com solução analítica |
| M005 | Métodos numéricos e transformadas | M004 | Euler, RK4, erro, convergência, Laplace/Fourier/Z introdutórias | Comparar integração e interpretar transformada | Solvers | Convergência RK4 e Laplace de degrau |
| M006 | Probabilidade e otimização | M002, M003 | Distribuições, média/covariância, Bayes, mínimos quadrados, custo e restrições | Ajustar modelo e quantificar ruído | Estatística/otimização | Ajuste linear de dados ruidosos |
| M007 | Python | M001 | Tipos, funções, arrays, NumPy, SciPy, SymPy, gráficos, testes | Escrever e validar programa científico | Code livre | Script com funções e testes |
| M009 | Mecânica clássica | M003, M004 | Newton, torque, energia, momento, inércia, atrito | Deduzir modelo mecânico | Modelo mecânico | Massa-mola-amortecedor |
| M010 | Eletricidade e eletrônica | M004 | Kirchhoff, RLC, potência, PWM, ponte H conceitual | Obter equações de circuito | Modelo eletromecânico | Resposta RC/RL |
| M011 | Sensores e atuadores | M009, M010 | Motor DC, servo, encoder, IMU, ruído, limites | Relacionar sinais e atuadores ao modelo | Componentes parametrizados | Modelo motor DC e sensor ruidoso |
| M013 | Introdução à robótica | M009 | Elos, juntas, DOF, configurações, arquiteturas | Definir estrutura e graus de liberdade | Montagem 3D básica | Montar cadeia 2R |
| M014 | Geometria robótica | M002, M013 | Frames, rotações, homogêneas, Euler e quatérnios introdutórios | Transformar coordenadas | Frames 3D | Compor duas transformações |
| M015 | Cinemática direta | M014 | DH, cadeia de transformações, pose, PoE introdutório | Calcular posição/orientação | FK | Comparar FK analítica e Studio |
| M016 | Cinemática inversa | M003, M015 | IK geométrica, Jacobiano introdutório, pseudoinversa, singularidades | Encontrar soluções e identificar limites | IK | Alvo alcançável/inalcançável 2R |
| M019 | Modelagem de sistemas | M004, M005, M009, M010 | Função de transferência, blocos, linearização, entrada/saída | Construir modelo SISO | Editor blocos | Modelo motor DC |
| M020 | Resposta dinâmica | M019 | Polos/zeros, degrau, impulso, erro, tempo e sobressinal | Medir desempenho temporal | Scope e métricas | Resposta de 1ª/2ª ordem |
| M021 | Estabilidade | M002, M020 | Polos, Routh-Hurwitz, lugar das raízes, noções Nyquist | Classificar estabilidade linear | Analisador de polos | Comparar sistemas estável/instável |
| M022 | Controladores clássicos | M007, M011, M021 | P/PI/PD/PID, sintonia, feedforward, saturação e anti-windup | Projetar e validar PID | PID livre | Controle de motor com carga |

## Produção de guias
Cada módulo deverá conter objetivos mensuráveis, aulas, formalismo, exemplos, códigos quando aplicáveis, experimentos guiados, exercícios, avaliação/rubrica, apostila PDF, resumo PDF e referências. Planejamento inicial: 6–10 aulas por módulo (108–180 guias), a refinar por autor; não confundir com os 1.440 guias estimados do currículo completo. Não publicar conteúdo apenas para cumprir quantidade.

## Sequência sugerida
M001 inicia; M002, M003 e M007 podem ocorrer em paralelo. M004→M005, M009/M010→M011, M013→M014→M015→M016, M019→M020→M021→M022. M006 pode ser paralela após M002/M003. Projetos P01/P02/P03 aplicam conhecimento; P04 demonstra futuro LQR/Kalman. Para atividades que exijam Python antes de M007, usar demonstração guiada e avaliação manual/alternativa; acesso livre só após M007.

## Modelo de metadados (exemplo)
```yaml
id: M002.A01
module: M002
title: Vetores e operações
language: pt-BR
status: draft
version: 1.0.0
estimated_minutes: 45
prerequisites: [COMP_M001_FOUNDATIONS]
competencies: [COMP_M002_VECTOR_BASICS]
guided_labs: [MATH_VECTOR_GUIDED]
assessment_required: true
```
IDs reais a validar no catálogo; YAML acima é exemplo, não registro publicado.

## Ementas de aulas propostas
### M001 — Matemática fundamental
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Funções, unidades, trigonometria, complexos, exponenciais/logaritmos; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Traçar senoide e identificar amplitude/frequência.
- Validação: Interpretar gráficos e resolver relações; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Plot de funções, condicionado aos requisitos.

### M002 — Álgebra linear
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Vetores, matrizes, bases, sistemas lineares, autovalores, SVD introdutória; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Transformação 2D e autovalores.
- Validação: Resolver Ax=b e interpretar transformação; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Matrizes, condicionado aos requisitos.

### M003 — Cálculo diferencial e integral
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Limites, derivadas, integrais, Taylor, gradiente e Jacobiano; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Derivar trajetória e integrar velocidade.
- Validação: Derivar velocidade e linearizar função; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Cálculo simbólico, condicionado aos requisitos.

### M004 — Equações diferenciais
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: EDOs de 1ª/2ª ordem, sistemas, equilíbrio e condições iniciais; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Massa-mola com solução analítica.
- Validação: Modelar e resolver EDO; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Simulador EDO, condicionado aos requisitos.

### M005 — Métodos numéricos e transformadas
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Euler, RK4, erro, convergência, Laplace/Fourier/Z introdutórias; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Convergência RK4 e Laplace de degrau.
- Validação: Comparar integração e interpretar transformada; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Solvers, condicionado aos requisitos.

### M006 — Probabilidade e otimização
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Distribuições, média/covariância, Bayes, mínimos quadrados, custo e restrições; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Ajuste linear de dados ruidosos.
- Validação: Ajustar modelo e quantificar ruído; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Estatística/otimização, condicionado aos requisitos.

### M007 — Python
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Tipos, funções, arrays, NumPy, SciPy, SymPy, gráficos, testes; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Script com funções e testes.
- Validação: Escrever e validar programa científico; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Code livre, condicionado aos requisitos.

### M009 — Mecânica clássica
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Newton, torque, energia, momento, inércia, atrito; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Massa-mola-amortecedor.
- Validação: Deduzir modelo mecânico; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Modelo mecânico, condicionado aos requisitos.

### M010 — Eletricidade e eletrônica
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Kirchhoff, RLC, potência, PWM, ponte H conceitual; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Resposta RC/RL.
- Validação: Obter equações de circuito; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Modelo eletromecânico, condicionado aos requisitos.

### M011 — Sensores e atuadores
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Motor DC, servo, encoder, IMU, ruído, limites; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Modelo motor DC e sensor ruidoso.
- Validação: Relacionar sinais e atuadores ao modelo; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Componentes parametrizados, condicionado aos requisitos.

### M013 — Introdução à robótica
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Elos, juntas, DOF, configurações, arquiteturas; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Montar cadeia 2R.
- Validação: Definir estrutura e graus de liberdade; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Montagem 3D básica, condicionado aos requisitos.

### M014 — Geometria robótica
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Frames, rotações, homogêneas, Euler e quatérnios introdutórios; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Compor duas transformações.
- Validação: Transformar coordenadas; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Frames 3D, condicionado aos requisitos.

### M015 — Cinemática direta
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: DH, cadeia de transformações, pose, PoE introdutório; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Comparar FK analítica e Studio.
- Validação: Calcular posição/orientação; exigir evidência verificável e rubrica versionada.
- Desbloqueio: FK, condicionado aos requisitos.

### M016 — Cinemática inversa
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: IK geométrica, Jacobiano introdutório, pseudoinversa, singularidades; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Alvo alcançável/inalcançável 2R.
- Validação: Encontrar soluções e identificar limites; exigir evidência verificável e rubrica versionada.
- Desbloqueio: IK, condicionado aos requisitos.

### M019 — Modelagem de sistemas
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Função de transferência, blocos, linearização, entrada/saída; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Modelo motor DC.
- Validação: Construir modelo SISO; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Editor blocos, condicionado aos requisitos.

### M020 — Resposta dinâmica
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Polos/zeros, degrau, impulso, erro, tempo e sobressinal; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Resposta de 1ª/2ª ordem.
- Validação: Medir desempenho temporal; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Scope e métricas, condicionado aos requisitos.

### M021 — Estabilidade
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: Polos, Routh-Hurwitz, lugar das raízes, noções Nyquist; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Comparar sistemas estável/instável.
- Validação: Classificar estabilidade linear; exigir evidência verificável e rubrica versionada.
- Desbloqueio: Analisador de polos, condicionado aos requisitos.

### M022 — Controladores clássicos
- A01: motivação, diagnóstico e aplicação na robótica.
- Núcleo: P/PI/PD/PID, sintonia, feedforward, saturação e anti-windup; distribuir em aulas progressivas, com demonstração e exercícios.
- Prática guiada: Controle de motor com carga.
- Validação: Projetar e validar PID; exigir evidência verificável e rubrica versionada.
- Desbloqueio: PID livre, condicionado aos requisitos.



## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

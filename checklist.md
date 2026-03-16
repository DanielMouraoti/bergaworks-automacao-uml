# Checklist — Requisitos e Diagramas (Eng. de Software)

## ATIVIDADE PRÁTICA — ANÁLISE E MODELAGEM DE SISTEMAS (PRÁTICA 01)
**Projeto:** Sistema de Automação do Escritório (BergaWorks Money)

---

## Contexto (resumo do problema)

A empresa BergaWorks Money (administração financeira para agropecuária) quer um sistema de automação para o escritório para resolver três pontos principais:

- **Acessibilidade:** facilitar o uso do escritório por uma funcionária com deficiência visual, principalmente no acesso por voz.
- **Segurança:** houve tentativa de invasão/saques no prédio comercial, então a empresa quer mais controle e monitoramento.
- **Economia de energia:** luzes e ar-condicionado ficam ligados por descuido, então o objetivo é automatizar o desligamento quando não houver pessoas.

A cliente prefere **controle local (on-premises)**, com pouca ou nenhuma dependência de nuvem. A internet deve ser **opcional**, usada principalmente para **envio de alertas** para o celular da diretora (ex.: WhatsApp/Telegram).

---

## Lista completa de requisitos (12 no total)

### 1) Requisitos Funcionais (RF) — 6 itens

**RF01 — Autenticação por voz para controle de acesso (restrito)**  
O sistema deve permitir abrir portas por comando de voz apenas para usuários autorizados.  
Autorizados: 4 pessoas (1 gerente/diretora + 3 funcionárias do RH).

**RF02 — Controle de iluminação por voz (geral)**  
O sistema deve permitir ligar/desligar luzes por comando de voz.  
Pode ser liberado para todos os funcionários.

**RF03 — Controle do ar-condicionado por voz (geral)**  
O sistema deve permitir ligar/desligar o ar-condicionado por comando de voz.

**RF04 — Economia de energia por presença (usando câmeras)**  
O sistema deve manter luzes e ar-condicionado ligados enquanto houver pessoas no ambiente.  
Quando não houver pessoas, deve desligar automaticamente.

**RF05 — Monitoramento por câmeras com alerta**  
O sistema deve detectar presença de pessoas pelas câmeras.  
Se detectar pessoa não reconhecida, deve enviar alerta para a responsável.

**RF06 — Gestão de perfis e permissões (segregação de acesso)**  
O sistema deve permitir configurar perfis de acesso por sala/ambiente.  
Ex.: sala do gerente e RH com acesso mais rígido.

---

### 2) Requisitos Não Funcionais (RNF) — 6 itens

**RNF01 — Segurança e privacidade (dados sensíveis)**  
O sistema deve proteger dados e registros (voz, imagens e logs), pois a empresa trabalha com informações financeiras sensíveis.

**RNF02 — Operação local (sem dependência de nuvem)**  
O sistema deve operar com servidor local (on-premises).  
Internet opcional, usada somente para envio de alertas.

**RNF03 — Disponibilidade no horário de funcionamento**  
O sistema deve estar disponível principalmente no horário comercial, sugerido como 08:30 a 18:00.

**RNF04 — Robustez a ruído e variações de voz**  
O reconhecimento de voz deve funcionar com ruído de fundo e variações naturais da fala.

**RNF05 — Confiabilidade (evitar falso positivo)**  
O sistema deve minimizar abertura indevida por ruídos, comandos não intencionais ou tentativa de imitação.

**RNF06 — Manutenibilidade (suporte sob demanda)**  
O sistema deve permitir manutenção via contrato com empresa externa, sem técnico dedicado.

---

# QUESTÃO 01 — Diagrama de Caso de Uso

## I) Requisitos apresentados (mínimo 3 de cada)

### Requisitos Funcionais escolhidos (3)
- **RF01 — Autenticação por voz para controle de acesso (restrito):** essencial para acessibilidade e segurança, pois restringe a abertura de portas a pessoas autorizadas.
- **RF04 — Economia de energia por presença (usando câmeras):** necessário para reduzir desperdício, automatizando luz e ar sem depender de sensor simples.
- **RF05 — Monitoramento por câmeras com alerta:** importante para reforçar segurança, gerando alerta quando houver presença suspeita.

### Requisitos Não Funcionais escolhidos (3)
- **RNF02 — Operação local (sem dependência de nuvem):** requisito-chave para evitar dependência de nuvem e risco de falhas de internet.
- **RNF04 — Robustez a ruído e variações de voz:** necessário para o comando de voz funcionar no dia a dia do escritório.
- **RNF05 — Confiabilidade (evitar falso positivo):** crítico para não abrir portas indevidamente.

## II) Diagrama
O diagrama de Caso de Uso está em `docs/diagrams/use-case.puml`.

## III) Resposta
**Pergunta:** Dos requisitos que você coletou, como é realizada a identificação de qual requisito é funcional e qual é requisito não funcional?

**Resposta:**  
Requisitos **funcionais (RF)** descrevem ações/funcionalidades do sistema, isto é, algo que o software precisa fazer (ex.: abrir porta por voz, controlar luz, detectar presença e enviar alerta).  
Requisitos **não funcionais (RNF)** descrevem condições, restrições ou qualidades do sistema (ex.: operar localmente, segurança e privacidade, disponibilidade no horário comercial, robustez a ruído e evitar falso positivo).

---

# QUESTÃO 02 — Diagrama de Classes

## I) Requisitos apresentados (mínimo 3 de cada)

### Requisitos Funcionais escolhidos (3) — diferentes da Questão 01
- **RF02 — Controle de iluminação por voz (geral):** funcionalidade do dia a dia para reduzir esquecimento e desperdício.
- **RF03 — Controle do ar-condicionado por voz (geral):** funcionalidade prática para facilitar uso e apoiar economia.
- **RF06 — Gestão de perfis e permissões (segregação de acesso):** necessário para garantir que nem todo mundo tenha acesso a áreas sensíveis.

### Requisitos Não Funcionais escolhidos (3) — diferentes da Questão 01
- **RNF01 — Segurança e privacidade (dados sensíveis):** essencial porque a empresa lida com dados financeiros.
- **RNF03 — Disponibilidade (08:30–18:00):** requisito de operação para o sistema estar disponível durante o trabalho.
- **RNF06 — Manutenibilidade (suporte sob demanda):** importante para a empresa não precisar manter um técnico dedicado.

## II) Diagrama
O diagrama de Classes está em `docs/diagrams/class-diagram.puml`.

## III) Resposta
**Pergunta:** Como fazemos para converter um requisito ou um grupo de requisitos em uma classe para o diagrama de classes?

**Resposta:**  
Começo identificando os termos principais que aparecem nos requisitos (por exemplo: usuário, sala, porta, luz, ar-condicionado, câmera, alerta) e transformo esses termos em **classes**. Depois, observo quais informações preciso guardar sobre cada termo (isso vira **atributos**) e quais ações precisam acontecer (isso vira **métodos**).  
Quando uma parte do requisito fala mais de “coordenação” (por exemplo, controlar acesso, decidir se abre ou não, enviar alerta), represento isso com uma **classe de controle/serviço** (por exemplo, `ControladorAcesso` e `ServicoNotificacao`). Por fim, ligo as classes mostrando como elas se relacionam (por exemplo, uma sala possui portas e dispositivos).
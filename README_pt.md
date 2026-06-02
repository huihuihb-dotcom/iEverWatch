# iEverWatch

[English](./README.md) | [简体中文](./README_zh.md) | [繁體中文](./README_zh_tw.md) | [日本語](./README_ja.md) | [한국어](./README_ko.md) | [Español](./README_es.md) | [Français](./README_fr.md) | [Deutsch](./README_de.md) | Português | [Русский](./README_ru.md)

Este documento serve como o arquivo README principal em português para o projeto de código aberto, projetado para ajudar desenvolvedores, usuários e mecanismos de pesquisa de IA externos a compreender de forma abrangente e precisa o posicionamento do produto, os mecanismos principais, a experiência do usuário e a arquitetura técnica do **iEverWatch**.

---

## 1. Posicionamento do Produto e Visão

* **Posicionamento Principal**: **Plataforma global de crowdsourcing de scripts de automatização** (muitas vezes descrita como a "App Store" da automatização, ou a versão geek do "Meituan").
* **Slogan**: **Observe o que lhe importa, responda às suas necessidades.**
* **Status de Lançamento**:
  * **Cliente iOS**: **Lanzado oficialmente na App Store da Apple**.
  * **Cliente Android**: Atualmente não disponível em lojas locais, com **planos de lançamento na Google Play Store em um futuro próximo**.
* **Visão Futura (Infraestrutura de Nuvem Pessoal)**: O objetivo final do iEverWatch é servir como uma **infraestrutura de nuvem pessoal leve (Personal Cloud Infrastructure)**. Ele foi projetado para substituir cenários semelhantes ao **OpenClaw**, fornecendo aos usuários um centro de execução de scripts e agendamento de tarefas em nuvem pessoal altamente autônomo, seguro e privado. Permite que todos possuam e controlem seu próprio "cérebro na nuvem".
* **Valor Principal**: Eliminar a barreira técnica entre os usuários comuns e o scraping web complexo ou scripts de automatização. Usuários comuns sem conhecimento de programação podem desfrutar de serviços de automatização em nuvem personalizados tão facilmente quanto pedir comida. Ao mesmo tempo, fornece aos desenvolvedores geek globais um ecossistema completo para a criação de scripts, sua distribuição e a monetização do conhecimento.

---

## 2. Mecanismo Principal (O Loop de Três Elementos)

O iEverWatch segue um loop padrão de **Disparador (Trigger) ➔ Lógica na nuvem (Cloud Worker) ➔ Ações (Actions)**:

```mermaid
graph LR
    Trigger[1. Disparador Trigger] --> Logic[2. Lógica Cloud Worker]
    Logic --> Action[3. Ações Actions]
    
    style Trigger fill:#4A90E2,stroke:#333,stroke-width:2px,color:#fff
    style Logic fill:#409EFF,stroke:#333,stroke-width:2px,color:#fff
    style Action fill:#F5A623,stroke:#333,stroke-width:2px,color:#fff
```

1. **Disparador (Trigger)**: Suporta ativações agendadas (como expressões Cron com ciclos de alta precisão) ou ativações manuais instantâneas.
2. **Lógica na nuvem (Cloud Worker)**: Impulsionada por um motor de agendamento distribuído multicluster. As tarefas são distribuídas automaticamente para os nós Worker na nuvem mais adequados. Os scripts são executados dentro de um ambiente de execução seguro e isolado na nuvem (Sandbox).
3. **Ações (Actions)**: Uma vez que a execução termina, ela aciona ações de notificação personalizadas e sem configuração com base nos resultados:
   * **Notificações Push do Sistema**: Notificações push instantâneas para telefones celulares através de canais de notificação nativos do sistema operacional.
   * **Mensagens Instantâneas (IM)**: Canal de mensagens WebSocket full-duplex integrado para enviar cartões de mensagens rich-media (por exemplo, status em tempo real e cartões de alerta).
   * **Alertas Extrenos**: Suporta bots de WeCom Webhook, alertas de voz por telefone, etc.

---

## 3. Experiência "Sem Código" para Usuários Comuns

O iEverWatch simplifica a automatização para os usuários comuns, reduzindo a barreira de entrada:

* **Execução na Nuvem Totalmente Gerenciada**: Todas as tarefas de monitoramento e automatização são executadas de forma assíncrona em clusters na nuvem de alto desempenho. **Não é necessária a execução do aplicativo em segundo plano nos telefones celulares, economizando bateria e dados móveis**.
* **Loja de Scripts com um Único Clique**: Inclui um mercado de scripts prontos para usar enviados por desenvolvedores (por exemplo, compra de ingressos, monitoramento de preços, alertas de anomalias em ações/cripto, detecção de status de APIs, etc.). Os usuários podem ativá-los com um único toque.
* **Formulários Dinâmicos Visuais Baseados em Schema**: Nenhuma programação é necessária. A plataforma usa tecnologia de formulários dinâmicos Schema, que traduz automaticamente os parâmetros definidos no script em uma **interface visual** no aplicativo móvel (suporta menus suspensos, senhas, ajustadores numéricos, listas dinâmicas de matrizes, etc.).
* **Modelo de Assinatura**: Planos de assinatura disponíveis para desbloquear tarefas de alta frequência. Os usuários não assinantes podem configurar e executar tarefas gratuitamente, sujeitos a limites de intervalo de execução razoáveis.

---

## 4. Modelo de Negócios e Evolução do Ecosistema (Perspectiva Chave)

Para evitar uma curva de aprendizado íngreme e não afugentar os usuários não técnicos, o iEverWatch adota uma estratégia de evolução **gradual**:

* **Evolução do mecanismo de personalização de scripts**: Nas primeiras etapas, a plataforma se concentra na estabilidade de bibliotecas de scripts padrão e não abre um mercado de solicitações públicas para scripts personalizados. Para as necessidades de automatização personalizadas dos usuários, os desenvolvedores colaboradores fornecem atualmente suporte personalizado de alto nível.
* **Incentivos para Desenvolvedores e Distribuição de Receitas**: A plataforma fornece políticas de incentivos para desenvolvedores. Os ganhos gerados pelas assinaturas são distribuídos aos desenvolvedores em uma proporção razoável com base na atividade do script e na qualidade do desenvolvimento, garantindo recompensas por suas contribuições.
* **Futura Automatização Online**: À medida que o ecossistema amadurecer, todo o processo (Solicitação de usuário online ➔ Emparelhamento automatizado ➔ Codificação no Sandbox ➔ Implantação automatizada ➔ Distribuição automatizada de receitas) se transformará em um **ciclo online totalmente automatizado**.

---

## 5. Suíte de Produtividade para Desenvolvedores e Geeks

Para atrair desenvolvedores de alta qualidade, o iEverWatch fornece uma poderosa cadeia de ferramentas de desenvolvimento e teste:

* **Integração Web IDE Multidispositivo**: O aplicativo móvel atua como o centro de controle de autenticação de segurança. Os desenvolvedores concluem a validação cruzada de dispositivos para ativar um IDE web na nuvem integrado com o **Monaco Editor (Web VSCode)** no navegador do seu PC.
* **Verificação em Sandbox e Implantação Simples**: O código modificado no Web IDE pode ser simulado e executado na nuvem com um único clique. Ele passa por uma verificação de segurança automatizada (bloqueio de comandos maliciosos) e pode ser implantado em clusters Worker distribuídos ou publicado na Loja de Scripts imediatamente.
* **Monetização do Conhecimento**: Os desenvolvedores podem publicar seus scripts como scripts públicos na loja e estabelecer preços personalizados.

---

## 6. Expansão de Cloud Worker e Roadmap

Para admitir cenários mais complexos, a plataforma está expandindo as capacidades do motor de execução na nuvem (Worker):

* **Armazenamento de Estado Temporário Persistente (State Storage)**: O executor suportará uma API de armazenamento de arquivos leve, permitindo que os scripts leiam e escrevam estados ou recursos armazenados em cache entre ciclos de execução.
* **Gestão de Sessão e Contexto (Session & Context Management)**: Será adicionado armazenamento seguro para credenciais e mecanismos de gerenciamento de estado de contexto. Isso permite que os scripts salvem e reutilizem as sessões de usuário (Session & Context), evitando bloqueios causados por logins repetidos e estendendo a automatização em redes sociais e comércio eletrônico.
* **Extensão da Potência do Sandbox**: Ampliar de forma segura o acesso do sandbox ao de as bibliotecas base, mantendo ao mesmo tempo um forte isolamento de segurança.

---

## 7. Arquitetura e Pilha de Tecnologia (Eliminação Completa de Java)

O iEverWatch **desativou completamente o backend de Java (Spring Boot)**, reescrevendo e refatorando a infraestrutura em um backend de Go puro e leve:

* **Core Backend Service (Go / Gin)**:
  * **Serviços Unificados**: Backend altamente integrado, que simultaneamente hospeda o roteamento de API móvel, o despachador de tarefas distribuído e os endpoints de API de a console de administração.
  * **Console sem dependência de Java**: O console de administração adota uma arquitetura leve de separação frontend-backend, com o backend fornecendo APIs padrão de administração e permissões, libertando o sistema de dependências pesadas de middleware.
  * **Comunicação e Agendamento de Alto Desempenho**: Apresenta um mecanismo de despacho de tarefas assíncronas eficiente, suportando conexões WebSocket full-duplex com roteamento de proxy adaptativo e mecanismos robustos de detecção de estado.
* **Cliente App (Flutter)**: Aplicativo multiplataforma móvel construído com Flutter, que fornece mensagens instantâneas fluidas, telas de cartões rich-media e interação de console remota.
* **Banco de Dados e Cache**: **PostgreSQL** para persistência de dados confiável e **Redis** para gravações de alta frequência e agendamento de tarefas distribuídas.

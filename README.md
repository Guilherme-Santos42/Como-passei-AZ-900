# Como-passei-AZ-900
Todo o conteúdo para passar no AZ-900!

Resumo: Princípios Básicos do Microsoft Azure e Conceitos de Nuvem
Módulo I – Introdução à Computação em Nuvem
A computação em nuvem
é a entrega de serviços de TI (como armazenamento, processamento e software) pela
Internet.

• Modelo de Responsabilidade Compartilhada
:
• IaaS (Infraestrutura como Serviço)
: O usuário gerencia sistemas operacionais, dados e aplicativos; o provedor cuida da
infraestrutura física.
• PaaS (Plataforma como Serviço)
: O provedor gerencia a infraestrutura e a plataforma; o usuário foca no
desenvolvimento de aplicações.
• SaaS (Software como Serviço)
: O provedor gerencia tudo; o usuário só precisa usar o software (ex.: Outlook,
Microsoft 365).
• Modelos de Nuvem
:
• Pública
(Azure, AWS): Recursos compartilhados, escaláveis e pagos conforme o uso.
• Privada
: Infraestrutura dedicada a uma única organização, com maior controle.
• Híbrida
: Combina nuvem pública e privada, permitindo flexibilidade e segurança.
• Multinuvem
: Uso de vários provedores (ex.: Azure + AWS) para evitar dependência.
• Ferramentas do Azure
:
• Azure Arc
: Gerencia ambientes híbridos e multinuvem.
• Solução VMware no Azure
: Migra cargas de trabalho VMware para o Azure.
• Modelo de Consumo (OpEx vs. CapEx)
:
• CapEx(Gasto de capital) : investimento alto em bens de capital que têm vida útil longa
• OpEx (Gasto Operacional)
: Pago conforme o uso, sem custos fixos altos.
Módulo II – Benefícios da Nuvem
1. Alta Disponibilidade
: Minimiza tempo de inatividade, mesmo durante falhas.
2. Escalabilidade
:
3. Vertical
: Aumenta capacidade de um recurso (ex.: mais CPU para uma VM).
• Horizontal
: Adiciona mais instâncias (ex.: mais VMs para balancear carga).
Confiabilidade
Resumo
domingo, 30 de novembro de 2025 00:41

Página 1 de AZ-900

• Confiabilidade
: Recuperação rápida de falhas.
• Previsibilidade
:
• Desempenho
: Garante recursos adequados para demandas.
• Custo
: Ferramentas como a
Calculadora de Preços do Azure
ajudam a estimar gastos.
• Segurança e Governança
: Conformidade com regulamentações e proteção de dados.
• Gerenciamento
:
• Portal Azure, CLI, PowerShell e APIs
para monitorar e ajustar recursos.
• Escalonamento automático
e alertas em tempo real.
Módulo III – Tipos de Serviços de Nuvem
1. IaaS (Infraestrutura como Serviço)
:
2. Controle total
sobre VMs, redes e armazenamento.
• Cenários
: Migração
lift-and-shift
, ambientes de teste.
• Responsabilidade
: Usuário gerencia SO, patches e segurança.
• PaaS (Plataforma como Serviço)
:
• Foco no
desenvolvimento de aplicações
sem gerenciar infraestrutura.
• Cenários
: Desenvolvimento de apps, análise de dados (BI).
• Responsabilidade
: Provedor cuida do SO e middleware.
• SaaS (Software como Serviço)
:
• Aplicativos prontos (ex.: Microsoft 365, Salesforce).
• Responsabilidade
: Provedor gerencia tudo; usuário só usa o software.
-------- xxxxxxxxxxxxxxxxx-------
Resumo: Arquitetura e Serviços do Microsoft Azure
Módulo I – Introdução ao Azure
O
Microsoft Azure
é uma plataforma de nuvem em constante expansão, oferecendo serviços para inovação e
resolução de desafios de negócios.
• Contas do Azure
: Requer uma
Página 2 de AZ-900

: Requer uma
assinatura
para acessar e utilizar os serviços.
• Infraestrutura Física
:
• Datacenters
: Base da infraestrutura global.
• Regiões
: Áreas geográficas com múltiplos datacenters (ex:
Brazil South
,
East US
).
• Zonas de Disponibilidade
: Datacenters isolados dentro de uma região (alta disponibilidade).
• Pares de Regiões
: Regiões emparelhadas para resiliência (ex:
East US
↔
West US
).
• Regiões Soberanas
: Isoladas para conformidade legal (ex:
Azure Government
).
• Infraestrutura de Gerenciamento
:
• Recursos
: Blocos básicos (VMs, redes, bancos de dados).
• Grupos de Recursos
: Agrupamentos lógicos de recursos.
• Assinaturas
: Unidades de cobrança e controle de acesso.
• Grupos de Gerenciamento
: Hierarquia para gerenciar múltiplas assinaturas.
Módulo II – Computação e Rede no Azure
1. Máquinas Virtuais (VMs)
:
2. IaaS
com controle total sobre o SO.
• Conjuntos de Escala de VM
: Dimensionamento automático de VMs idênticas.
• Conjuntos de Disponibilidade
: Distribuição em domínios de falha/atualização.
• Área de Trabalho Virtual do Azure
: Virtualização de desktops e aplicativos na nuvem.
• Contêineres
:
• Instâncias de Contêiner (ACI)
: PaaS para execução rápida de contêineres.
• AKS (Azure Kubernetes Service)
: Orquestração de contêineres.
Azure Functions
Página 3 de AZ-900

• Azure Functions
: Computação
serverless
baseada em eventos.
• Serviço de Aplicativo
: Hospedagem de aplicativos web/mobile sem gerenciar infraestrutura.
• Rede Virtual do Azure
:
• Isolamento e Segmentação
: Sub-redes e grupos de segurança (NSGs).
• Conectividade
: VPN (site a site/ponto a site),
ExpressRoute
(conexão privada).
• Balanceamento de Carga
: Distribuição de tráfego entre recursos.
Módulo III – Armazenamento no Azure
• Contas de Armazenamento
: Namespace único para dados (HTTP/HTTPS).
• Redundância
:
• LRS
(local
três cópias dos dados
dentro de um único datacenter),
ZRS
(zona de disponibilidade,
três zonas de disponibilidade
em uma mesma região),
GRS/GZRS
(geográfica).
• Serviços de Armazenamento
:
• Blobs
: Armazenamento de objetos (dados não estruturados).
• Arquivos
: Compartilhamentos gerenciados (SMB/NFS).
• Filas
: Mensagens assíncronas.
• Discos
: Armazenamento em blocos para VMs.
• Tabelas
: Banco NoSQL para dados estruturados.
• Migração de Dados
:
• Azure Migrate
: Avaliação e migração para a nuvem.
• Azure Data Box
: Transferência offline de grandes volumes.
• AzCopy/Storage Explorer
: Ferramentas para movimentação de arquivos.
Módulo IV – Identidade, Acesso e Segurança
Microsoft Entra ID
Página 4 de AZ-900

1. Microsoft Entra ID
:
2. Autenticação
(SSO, MFA, sem senha).
• Sincronização com AD local
via
Azure AD Connect
.
• Azure AD Domain Services
: Serviços de domínio gerenciados.
• Acesso Condicional
: Políticas baseadas em sinais (localização, dispositivo, risco).
• RBAC (Controle de Acesso Baseado em Função)
: Permissões mínimas para recursos.
• Modelo de Confiança Zero
:
• Verificação explícita, privilégios mínimos, assume violações.
• Defesa em Profundidade
:
• Camadas de segurança (física, rede, aplicação, dados).
• Microsoft Defender para Nuvem
:
• Proteção híbrida/multinuvem
(AWS, GCP).
• Detecção de ameaças
em serviços PaaS, dados e redes.
-------------------xxxxxxxxxxxxxxxxxxxxxxxxx--------------------------------
Resumo: Gerenciamento, Governança e Monitoramento no Azure
Módulo I: Gerenciamento de Custos no Azure
• Fatores que impactam custos (OpEx)
:
Tipo de recurso, consumo, manutenção, localização geográfica (custos de energia,
impostos), tipo de assinatura e Azure Marketplace.
•
• Calculadoras do Azure
:
• Calculadora de Preços
: Estima custos de provisionamento de recursos.
• Calculadora de TCO (Custo Total de Propriedade)
: Compara infraestrutura local com a nuvem do Azure.
• Gerenciamento de Custos
:
• Análise de custos
: Visualização de gastos por ciclo de cobrança, região, recurso, etc.
• Alertas
: Orçamento, crédito e cota de gastos.
• Orçamentos
: Limites de gastos para controle financeiro.
• Tags
: Metadados para organização e rastreamento de recursos.
Módulo II: Governança e Conformidade no Azure
• Microsoft Purview
:

Página 5 de AZ-900

:
• Governança unificada de dados (local, multicloud e SaaS).
• Soluções de
risco e conformidade
(monitoramento de dados no Microsoft 365).
Recursos: Descoberta automatizada, classificação de dados sensíveis e linhagem de
dados.
•
• Azure Policy
:
• Cria e gerencia políticas para garantir conformidade com padrões corporativos.
• Iniciativas
: Agrupamento de políticas relacionadas.
• Bloqueios de recursos
:
• Evita exclusão ou modificação acidental (tipos:
CanNotDelete
e
ReadOnly
).
• Portal de Confiança do Serviço
:
• Acesso a informações sobre segurança, privacidade e conformidade da Microsoft.
Módulo III: Ferramentas de Gerenciamento e Implantação
• Ferramentas para interagir com o Azure
:
• Portal do Azure
: Interface gráfica para gerenciamento.
• Azure PowerShell
e
CLI(bash) do Azure
: Linha de comando para automação.
• Azure Cloud Shell
: Shell baseado em navegador.
• Azure Arc
:
• Gerencia recursos locais e multicloud como se estivessem no Azure.
• Azure Resource Manager (ARM)
:
• Gerencia implantações via
modelos declarativos (JSON)
.
• Benefícios: Infraestrutura como código, orquestração, controle de acesso (RBAC).
• Modelos ARM
e
Bicep
(linguagem simplificada para implantação).
Módulo IV: Monitoramento no Azure
• Assistente do Azure
:
• Recomendações para otimizar confiabilidade, segurança, desempenho e custos.
• Integridade do Serviço do Azure
:
Combina:
Página 6 de AZ-900

• Combina:
• Status do Azure
(visão global).
• Saúde do Serviço
(status por região/serviço).
• Resource Health
(saúde de recursos específicos).
• Azure Monitor
:
• Coleta e analisa dados de recursos (Azure, locais ou multicloud).
• Log Analytics
: Consulta logs de dados monitorados.
• Alertas
: Notificações e ações automatizadas baseadas em condições.
• Application Insights
: Monitoramento de aplicações web (em qualquer ambiente).
Adições :
1. 1.
1. Conceitos Fundamentais de Nuvem (NIST)
2. Autoatendimento sob demanda
→ Provisionamento rápido sem interação humana.
• Amplo acesso à rede
→ Serviços acessíveis de qualquer lugar via internet.
• Pool de recursos
→ Multilocação (recursos compartilhados entre clientes).
• Elasticidade rápida
→ Escalabilidade automática conforme demanda.
• Serviço mensurável
→ Cobrança por uso (pay-as-you-go).
3. 2.
2. Benefícios Adicionais da Nuvem
Economia de escala
→ Redução de custos devido à infraestrutura compartilhada da Microsoft.
Sustentabilidade
→ Datacenters Azure com eficiência energética e baixo carbono.
1. 3.
3. Serviços do Azure a Incluir
Bancos de Dados
• Azure SQL Database
(PaaS) vs.
SQL Server em VM
(IaaS).
• Azure Cosmos DB
(NoSQL globalmente distribuído).
IA e Big Data
• Azure Machine Learning
(criação de modelos de IA).
• Cognitive Services
(APIs prontas para visão computacional, NLP).
• Azure Synapse Analytics
(análise de dados em larga escala).
Página 7 de AZ-900

(análise de dados em larga escala).
IoT (Internet das Coisas)
• Azure IoT Hub
(gerenciamento de dispositivos IoT).
• Azure Sphere
(segurança para dispositivos IoT).
1. 4.
4. Segurança e Conformidade
Ferramentas de Segurança
• Azure Key Vault
→ Armazena segredos, chaves e certificados.
• Azure DDoS Protection
→ Defesa contra ataques de negação de serviço.
• Microsoft Defender for Cloud
→ Recomendações de segurança e
Secure Score
.
SLA (Service Level Agreement)
• Exemplo: "99,9% de disponibilidade" → Se não for atendido, créditos são fornecidos.
• Tipos de compensação
: Geralmente descontos na fatura.
Certificações de Conformidade
• GDPR
(proteção de dados na UE),
ISO 27001
(segurança da informação),
HIPAA
(saúde).
1. 5.
5. Ferramentas de Migração
2. Azure Site Recovery
→ Migração e recuperação de desastres de VMs.
• Azure Database Migration Service
→ Migra bancos de dados para a nuvem.
3. 6.
6. Serverless vs. PaaS (Diferença-Chave)
Pass -> •
Oferece um ambiente
pronto para desenvolvimento/deploy
de aplicações (ex.: Azure App Service, Google App Engine).
Serverless -> •
Foco na
execução de funções ou microsserviços
(ex.: Azure Functions, AWS Lambda).
1. 7.
7. Gerenciamento de Custos
2. Tipos de assinatura
: Pay-as-you-go, Enterprise Agreement (descontos), Azure Free Account.
• Reservas de VM
→ Economia com compromisso antecipado (até 72% mais barato).
3. 8.
8. Governança no Azure
Página 8 de AZ-900

8. Governança no Azure
4. Azure Blueprints
→ Modelos padronizados para implantações repetíveis.
• Cloud Adoption Framework (CAF)
→ Guia da Microsoft para adoção da nuvem.

Princípios básicos do Microsoft Azure: descrever os conceitos de
nuvem
O Microsoft Azure é uma plataforma de computação em nuvem com um conjunto de serviços em
constante expansão para ajudá-lo a criar soluções para atender às suas metas de negócios.
MÓDULO I
introdução à computação em nuvem
A computação em nuvem é a entrega de serviços de computação pela Internet.
Descrever o modelo de responsabilidade compartilhada
A IaaS coloca a maior responsabilidade sobre o consumidor, com o provedor de nuvem sendo
responsável pelas questões básicas de segurança física, energia e conectividade. Na outra ponta do
espectro, o SaaS coloca a maior parte da responsabilidade no provedor de nuvem. A PaaS, sendo um
meio termo entre IaaS e SaaS, situa-se no meio desses dois cenários e distribui uniformemente a
responsabilidade entre o provedor de nuvem e o consumidor.
Definir modelos de nuvem
O que são modelos de nuvem? Os modelos de nuvem definem o tipo de implantação de
recursos de nuvem. Os três principais modelos de nuvem são:
privado, público e híbrido.
Nuvem privada
Ela é uma nuvem (que fornece serviços de TI pela Internet)
usada por uma única entidade
. A nuvem privada fornece um controle muito maior para a empresa e o departamento de
TI.
Nuvem pública
Uma nuvem pública é criada, controlada e mantida por um provedor de nuvem de terceiros.
Com uma nuvem pública, qualquer pessoa que queira comprar serviços de nuvem pode
acessar e usar os recursos. A disponibilidade pública geral é uma diferença fundamental
Nuvem híbrida
usa nuvens públicas e privadas em um ambiente interconectado.
Um ambiente de nuvem híbrida pode ser usado para permitir que uma nuvem privada
escale para atender a uma demanda maior temporária implantando recursos de nuvem
pública.
A nuvem híbrida pode ser usada para fornecer uma camada adicional de segurança.
Várias nuvens
Em um cenário de várias nuvens,
você usa vários provedores de nuvem pública
.você lida com dois (ou mais) provedores de nuvem pública e gerencia recursos e segurança
em ambos os ambientes.
Azure Arc
O Azure Arc é um conjunto de tecnologias que ajuda a gerenciar seu ambiente de nuvem.
Solução VMware no Azure
E se você já estiver estabelecido com o VMware em um ambiente de nuvem privada, mas
quiser migrar para uma nuvem pública ou híbrida?A Solução VMware no Azure permite
Página 9 de AZ-900

quiser migrar para uma nuvem pública ou híbrida?A Solução VMware no Azure permite
executar suas cargas de trabalho do VMware no Azure com integração e escalabilidade total
Descrever o modelo baseado em consumo
A
CapEx
normalmente
é uma despesa inicial única para comprar ou proteger recursos tangíveis.
a
OpEx
é o
gasto
de capital em
serviços ou produtos ao longo do tempo
.
( ex.:
O aluguel de um centro de convenções
)
Comparar os modelos de preços de nuvem
Você pode tratar os recursos de nuvem como faria com os recursos em seu próprio
datacenter. Mas, ao contrário do seu próprio datacenter, ao terminar de usar os recursos de
nuvem, basta devolvê-los.
Você é cobrado apenas pelo que usa.
MÓDULO II
Descrever os benefícios do uso de serviços de nuvem
Descrever os benefícios da alta disponibilidade e da escalabilidade na
nuvem
Alta disponibilidade
A alta disponibilidade se
concentra em garantir a disponibilidade máxima, independentemente de interrupções ou
eventos que possam ocorrer.
Escalabilidade
A escalabilidade refere-se à
capacidade de ajustar recursos para atender à demanda
.
Dimensionamento vertical
Com a escala vertical, se você estivesse desenvolvendo um aplicativo e precisasse de mais
capacidade de processamento, poderia escalar verticalmente
para adicionar mais CPUs ou RAM à máquina virtual
.
Dimensionamento horizontal
Com a escala horizontal, se você experimentasse um salto repentino acentuado na
demanda, seus recursos implantados poderiam ser expandidos (automaticamente ou
manualmente). Por exemplo, você pode
adicionar máquinas virtuais ou contêineres por meio da expansão
.
Descrever os benefícios da confiabilidade e da previsibilidade na
nuvem
Confiabilidade
A confiabilidade é a
capacidade de um sistema se recuperar de falhas e continuar funcionando.
Página 10 de AZ-900

capacidade de um sistema se recuperar de falhas e continuar funcionando.
Também é um dos pilares do Microsoft Azure Well-Architected Framework.
Previsibilidade
A previsibilidade na nuvem permite que você avance com confiança. A previsibilidade pode
ser focada na previsibilidade de desempenho ou na previsibilidade de custos.
Desempenho
A previsibilidade de desempenho concentra-se na previsão dos recursos necessários para
oferecer uma experiência positiva para seus clientes.
Custo
A previsibilidade de custos está focada em prever ou projetar os gastos com serviços de
nuvem
.
Operando na nuvem e usando análise de nuvem e informações, você pode prever custos
futuros e ajustar seus recursos conforme necessário. Você pode até mesmo usar
ferramentas como o TCO (Custo Total de Propriedade) ou a Calculadora de Preços para
obter uma estimativa de possíveis gastos na nuvem.
Descrever os benefícios da segurança e da governança na nuvem
Se você estiver implantando infraestrutura como serviço ou software como serviço, os
recursos de nuvem vão dar suporte à governança e à conformidade.
Descrever os benefícios da capacidade de gerenciamento na nuvem
Gerenciamento da nuvem
gerenciamento da nuvem diz respeito a gerenciar seus recursos de nuvem.
• Escalar automaticamente
• Implantar recursos
• Monitorar a integridade dos recursos
• Receber alertas automáticos
Gerenciamento na nuvem
O gerenciamento na nuvem diz respeito à maneira de gerenciar seu ambiente de nuvem e
seus recursos.Você pode gerenciá-los:
• Por meio de um portal da Web.
• Usando uma interface de linha de comando.
• Usando APIs.
• Usando o PowerShell.
MÓDULO III
Descrever os tipos de Serviço de Nuvem
Descrever a infraestrutura como serviço
O IaaS (infraestrutura como serviço) é a categoria mais flexível de serviços de nuvem, pois
oferece o máximo de controle sobre os recursos de nuvem.
Modelo de responsabilidade compartilhada
O modelo de responsabilidade compartilhada se aplica a todos os tipos de serviço de
nuvem. No IaaS, a maior parte da responsabilidade fica com você. O provedor de nuvem é
responsável por manter a infraestrutura física e o acesso à Internet. Você é responsável por:
instalação e configuração, aplicação de patch, atualizações e segurança.
Cenários
Migração lift-and-shift: Você está configurando recursos de nuvem semelhantes aos do
datacenter local e apenas migra os elementos em execução local para execução na
infraestrutura IaaS.
•

Teste e desenvolvimento: você estabeleceu configurações para ambientes de
desenvolvimento e teste que precisa replicar rapidamente.
•
Você pode inicializar ou desativar os diferentes ambientes rapidamente com uma
estrutura de IaaS, mantendo o controle completo.
Página 11 de AZ-900

estrutura de IaaS, mantendo o controle completo.
Descrever a plataforma como serviço
O PaaS é adequado para fornecer um ambiente de desenvolvimento completo sem a
preocupação de manter toda a infraestrutura de desenvolvimento.
Modelo de responsabilidade compartilhada
No modelo de PaaS, o provedor de nuvem também mantém os sistemas operacionais, os
bancos de dados e as ferramentas de desenvolvimento. Pense no PaaS como o uso de um
computador conectado ao domínio: o departamento de TI mantém o dispositivo com
atualizações, patches e renovações regulares.
Cenários
Estrutura de desenvolvimento: O PaaS fornece uma estrutura que os desenvolvedores
podem usar como base para desenvolver ou personalizar aplicativos baseados em nuvem.
Semelhante à forma como você cria uma macro do Excel, o PaaS permite aos
desenvolvedores criar aplicativos usando componentes de software internos.
Análise ou business intelligence: as ferramentas fornecidas como serviço com o PaaS
permitem que as organizações analisem e minerem dados, encontrando insights e padrões e
prevendo resultados para aprimorar a previsão, as decisões de design de produto, o retornos
sobre investimentos e outras decisões de negócios.
•

Descrever o software como serviço
O SaaS (software como serviço) é o modelo de serviço de nuvem mais completo do ponto
de vista do produto.
Com o SaaS, você está essencialmente alugando ou usando um aplicativo totalmente
desenvolvido
. Email, software financeiro, aplicativos de mensagens e software de conectividade são
exemplos comuns de uma implementação de SaaS.
Modelo de responsabilidade compartilhada
O SaaS é o modelo que coloca a maior responsabilidade sobre o provedor de nuvem e a
menor responsabilidade com o usuário. Em um ambiente de SaaS, você é responsável pelos
dados que coloca no sistema, pelos dispositivos que permite que se conectem ao sistema e
pelos usuários que têm acesso. Quase todo o resto é responsabilidade do provedor de
nuvem.
Cenários
Alguns cenários comuns de SaaS são:
• Email e mensagens.
• Aplicativos de produtividade empresarial.
• Controle de finanças e despesas.
Conceitos básicos do Microsoft Azure: descrever a arquitetura e os
serviços do Azure
MÓDULO I
O que é o Microsoft Azure
O Azure é um conjunto de serviços de nuvem em constante expansão que ajudam você a
enfrentar os desafios de negócios atuais e futuros
O que o Azure oferece?
Inovação ilimitada.
Introdução a contas do Azure
Para criar e usar os serviços do Azure, você precisa de uma assinatura do Azure.
Descrever a infraestrutura física do Azure
Os principais componentes da arquitetura do Azure podem ser divididos em dois
agrupamentos principais: a infraestrutura física e a infraestrutura de gerenciamento.
Infraestrutura física
Página 12 de AZ-900

Infraestrutura física
A infraestrutura física do Azure começa com datacenters
.
Regiões
É uma área geográfica ampla, como "Brasil Sul" ou "Leste dos EUA". Cada região contém vários
datacenters próximos uns dos outros para oferecer serviços de nuvem. Exemplos: "East US", "West
Europe", "Brazil South".
Zonas de Disponibilidade
Dentro de uma região, são datacenters fisicamente separados (com energia, resfriamento e redes
independentes) que garantem alta disponibilidade. Uma região geralmente tem pelo menos 3
zonas. Exemplo: East US tem Zone 1, Zone 2, Zone 3.
Resumo rápido:
• A região é o local geográfico (macro).
• A zona de disponibilidade é uma subdivisão dentro da região (micro, com alta resiliência).
Pares de regiões
A maioria das regiões do Azure é emparelhada a outra região na mesma geografia
(como EUA, Europa ou Ásia) a pelo menos 300 milhas (cerca de 480 km) de distância.
Regiões soberanas
Além das regiões normais, o Azure também tem regiões soberanas.
Regiões soberanas são instâncias do Azure isoladas da instância principal do Azure.
Talvez seja necessário usar uma região soberana para fins legais ou de conformidade.
Descrever a infraestrutura de gerenciamento do Azure
A infraestrutura de gerenciamento inclui recursos do Azure e grupos de recursos,
assinaturas e contas.
Recursos e grupos de recursos do Azure
Um recurso é o bloco de construção básico do Azure.
Qualquer coisa que você criar, provisionar, implantar etc. é um recurso.
VMs (máquinas virtuais), redes virtuais, bancos de dados, serviços cognitivos etc. são todos
considerados recursos no Azure.
Os grupos de recursos são simplesmente agrupamentos de recursos.
Quando você cria um recurso, é necessário colocá-lo em um grupo de recursos.
Assinaturas do Azure
No Azure, as assinaturas são uma unidade de gerenciamento, cobrança e escala.
Semelhante a como os grupos de recursos são um modo de organizar logicamente os
recursos, as assinaturas permitem organizar logicamente seus grupos de recursos e facilitar
a cobrança.
Limite de cobrança
: Esse tipo de assinatura determina como uma conta do Azure é cobrada pelo uso do Azure.
Limite de controle de acesso
: O Azure aplica políticas de gerenciamento de acesso no nível da assinatura e você pode
criar assinaturas separadas para refletir diferentes estruturas organizacionais.
Resumo rápido:
• Cobrança = $$ dinheiro e faturas.
• Controle de acesso = permissões e segurança.
Grupos de gerenciamento do Azure
são uma estrutura de organização hierárquica usada para gerenciar múltiplas assinaturas
(subscriptions) do Azure de maneira centralizada.
Em outras palavras, eles permitem que você:

Página 13 de AZ-900

• Agrupe várias assinaturas em conjuntos lógicos.
• Aplique políticas (via Azure Policy) de maneira uniforme a todas as assinaturas do grupo.
Defina permissões de acesso (RBAC - Controle de Acesso Baseado em Função) em nível de
grupo, afetando todas as assinaturas e recursos abaixo dele.
•
Descrever os serviços de computação e rede do Azure
MÓDULO II
Descrever máquinas virtuais do Azure
Com as VMs (Máquinas Virtuais) do Azure, você pode criar e usar VMs na nuvem. As VMs fornecem
IaaS (infraestrutura como serviço) na forma de um servidor virtualizado e podem ser usadas de
várias maneiras.
As VMs são uma opção ideal quando você precisa de:
• Controle total sobre o SO (sistema operacional).
• Capacidade para executar um software personalizado.
• Usar configurações personalizadas de hospedagem.
Dimensionar VMs no Azure
conjuntos de escala de máquina virtual
Os Conjuntos de Dimensionamento de Máquinas Virtuais
permitem criar e gerenciar um grupo de VMs idênticas e com balanceamento de carga
.
O número de instâncias de VM pode aumentar ou diminuir automaticamente em resposta à
demanda ou você pode defini-lo para uma escala com base em uma agenda definida.
Conjuntos de disponibilidade da máquina virtual
Os conjuntos de disponibilidade foram projetados para
garantir que as VMs escalonem atualizações e tenham conectividade de rede e energia
variadas, impedindo que você perca todas as suas VMs com uma só falha de rede ou
energia.
A disponibilidade atinge esses objetivos agrupando VMs de duas maneiras: atualizar
domínio e domínio de falha.
Domínio de atualização
: O domínio de atualização agrupa VMs que podem ser reinicializadas ao mesmo tempo.
Essa configuração permite aplicar atualizações sabendo que apenas um agrupamento de
domínio de atualização está offline por vez.
Domínio de falha
: o domínio de falha agrupa suas VMs por origem de energia comum e comutador de rede.
Por padrão, um conjunto de disponibilidade divide suas VMs em até três domínios de falha.
Resumo rápido:
• Dimensionamento = crescer/diminuir conforme a necessidade.
• Disponibilidade = ficar sempre no ar, mesmo se algo físico quebrar.
Migrar para a nuvem com VMs
As VMs também são uma excelente opção quando você migra de um servidor físico para a
nuvem (também conhecido como lift-and-shift).
Você pode criar uma imagem do servidor físico e hospedá-la em uma VM com poucas ou
nenhuma alteração. Assim como um servidor local físico, você deve manter a VM: você é
responsável por manter o sistema operacional e o software instalados.
Descrever a área de trabalho virtual do Azure
Outro tipo de máquina virtual é a Área de Trabalho Virtual do Azure.
A Área de Trabalho Virtual do Azure é um serviço de virtualização de aplicativos e área de
trabalho que é executado na nuvem.
Ele permite que você use uma versão hospedada na nuvem do Windows de qualquer local.
Página 14 de AZ-900

Ele permite que você use uma versão hospedada na nuvem do Windows de qualquer local.
Descrever contêineres do Azure
Se você quer executar várias instâncias de um aplicativo em um só computador host, os
contêineres são uma ótima opção.
O que são contêineres?
Contêineres são um ambiente de virtualização.Os contêineres são leves e projetados para
serem criados, dimensionados e interrompidos dinamicamente.
É possível criar e implantar máquinas virtuais à medida que a demanda do aplicativo
aumenta, mas os contêineres são um método mais leve e ágil.
Instâncias de Contêiner do Azure
As Instâncias de Contêiner do Azure oferecem a maneira mais rápida e simples de executar
um contêiner no Azure, sem a necessidade de gerenciar máquinas virtuais nem adotar
serviços adicionais.
Instâncias de Contêiner do Azure são uma oferta de PaaS (plataforma como serviço).
Aplicativos de Contêiner do Azure
Os Aplicativos de Contêiner do Azure são semelhantes, em muitos aspectos, a uma instância
de contêiner
.
Eles permitem que você comece a trabalhar imediatamente, removem a parte de
gerenciamento de contêineres e são uma oferta de PaaS.
Serviço de Kubernetes do Azure
O Serviço de Kubernetes do Azure (AKS)
é um serviço de orquestração de contêiner.
Um serviço de orquestração gerencia o ciclo de vida dos contêineres
Usar contêineres em suas soluções
Contêineres geralmente são usados para criar soluções que utilizam uma arquitetura de
microsserviço.
Essa arquitetura é onde você divide as soluções em partes menores e independentes. Por
exemplo, você pode dividir um site em um contêiner que hospeda o front-end, outro que
hospeda o back-end e um terceiro para o armazenamento. Essa divisão permite separar as
partes do aplicativo em seções lógicas que podem ser mantidas, dimensionadas ou
atualizadas de forma independente.
Resumo rápido:
• VM = pesado, seguro, sistema completo.
• Container = leve, rápido, app isolado.
Descrever funções do Azure
O Azure Functions é uma opção de computação sem servidor controlada por eventos que
não requer a manutenção de máquinas virtuais ou contêineres.
Se você criar um aplicativo usando VMs ou contêineres, esses recursos precisarão estar "em
execução" para que seu aplicativo funcione. Com o Azure Functions, um evento desperta a
função, reduzindo a necessidade de manter os recursos provisionados quando não há
eventos.
Usar o Azure Functions é ideal quando você está preocupado apenas com o código que
executa o serviço, e não com a plataforma ou a infraestrutura subjacente.
As funções costumam ser usadas quando você precisa executar um trabalho em resposta a
um evento (geralmente por meio de uma solicitação REST), um temporizador ou uma
mensagem de outro serviço do Azure e quando esse trabalho pode ser concluído dentro de
segundos.
Descrever as opções de hospedagem de aplicativo
Serviço de aplicativo do Azure
O Serviço de Aplicativo
Página 15 de AZ-900

O Serviço de Aplicativo
permite que você crie e hospede aplicativos Web, trabalhos em segundo plano, back-ends
de dispositivos móveis e APIs RESTful na linguagem de programação de sua escolha sem
gerenciar a infraestrutura.
Ele oferece dimensionamento automático e alta disponibilidade.
Descrever a rede virtual do Azure
As redes virtuais e as sub-redes virtuais do Azure permitem que recursos do Azure, como
VMs, aplicativos Web e bancos de dados, comuniquem-se uns com os outros, com usuários
na Internet e com computadores cliente locais.
A rede virtual do Azure dá suporte a pontos de extremidade públicos e privados para
habilitar a comunicação entre recursos externos ou internos com outros recursos internos.
Pontos de extremidade públicos têm um endereço IP público e podem ser acessados de
qualquer lugar do mundo.
•
Pontos de extremidade privados existem em uma rede virtual e têm um endereço IP privado
dentro do espaço de endereço dessa rede virtual.
•
Isolamento e segmentação
A rede virtual do Azure permite criar várias redes virtuais isoladas.
Para resolução de nomes, você pode usar o serviço de resolução de nomes integrado ao
Azure. Você também pode configurar a rede virtual para usar um servidor DNS interno ou
externo.
Comunicação pela Internet
É possível habilitar conexões de entrada da Internet atribuindo um endereço IP público a
um recurso do Azure ou colocar o recurso atrás de um balancear carga público.
Comunicação entre recursos do Azure
Você pode fazer isso de duas maneiras:
Os pontos de extremidade de serviço
podem se conectar a outros tipos de recursos do Azure
, como bancos de dados SQL do Azure e contas de armazenamento
As redes virtuais podem conectar não apenas VMs, mas outros recursos do Azure, como
Ambiente do Serviço de Aplicativo para Power Apps, Serviço de Kubernetes do Azure e os
conjuntos de dimensionamento de máquinas virtuais do Azure.
•

Comunicação com os recursos locais
As conexões de rede virtual privada ponto a site são de um computador fora da organização
de volta para a rede corporativa.
Redes virtuais privadas site a site vinculam seu dispositivo VPN ou gateway de VPN local ao
Gateway de VPN do Azure em uma rede virtual.
O Azure ExpressRoute fornece uma conectividade privada dedicada para o Azure que não
passa pela Internet.
Rotear tráfego de rede
Por padrão, o Azure faz o roteamento de tráfego entre sub-redes em redes virtuais
conectadas, em redes locais e na Internet.
Você também pode controlar o roteamento e substituir essas configurações da seguinte
maneira:
As tabelas de rotas permitem definir regras sobre como o tráfego deve ser direcionado. Você
pode criar tabelas de rotas personalizadas que controlam como os pacotes são encaminhados
entre as sub-redes.
•

O BGP (Border Gateway Protocol) funciona com Gateways de VPN do Azure, Servidor de Rota
do Azure ou Azure ExpressRoute para propagar as rotas BGP locais para redes virtuais do
Azure.
•

Filtrar tráfego de rede
As redes virtuais do Azure
permitem filtrar o tráfego entre sub-redes usando as seguintes abordagens:
Grupos de segurança de rede são recursos do Azure que podem conter várias regras de
Página 16 de AZ-900

Grupos de segurança de rede são recursos do Azure que podem conter várias regras de
segurança de entrada e saída.
Soluções de virtualização de rede são VMs especializadas que podem ser comparadas a um
dispositivo de rede protegida.
Conectar redes virtuai
S
Você pode vincular redes virtuais usando o emparelhamento dessas redes.
O emparelhamento permite que duas redes virtuais se conectem diretamente entre si
Descrever redes virtuais privadas do Azure
Uma VPN (rede virtual privada) usa um túnel criptografado dentro de outra rede. As VPNs
costumam ser implantadas para conectar duas ou mais redes privadas confiáveis entre si em
uma rede não confiável
(normalmente a Internet pública)
Gateways VPN
Um gateway de VPN
é um tipo de gateway de rede virtual.
As instâncias do Gateway de VPN do Azure são implantadas em uma subrede dedicada da
rede virtual e permitem a seguinte conectividade:
• Conecte datacenters locais a redes virtuais por meio de uma conexão site a site.
• Conecte dispositivos individuais a redes virtuais por meio de uma conexão ponto a site.
• Conecte redes virtuais a outras redes virtuais por meio de uma conexão rede a rede.
Ao configurar um gateway de VPN, você deve especificar o tipo de VPN: baseada em política
ou baseada em rota. A principal distinção entre esses dois tipos
é como eles determinam qual tráfego precisa de criptografia.
No Azure, independentemente do tipo de VPN, o método de autenticação empregado é
uma chave pré-compartilhada.
Gateways de VPN baseados em política especificam estaticamente o endereço IP dos
pacotes que devem ser criptografados por meio de cada túnel.
Em gateways baseados em rota, os túneis IPSec são modelados como um adaptador de rede
ou uma interface de túnel virtual.
Cenários de alta disponibilidade
Se você está configurando uma VPN para manter suas informações seguras, é importante
ter certeza de que ela é uma configuração VPN altamente disponível e tolerante a falhas. Há
alguns modos de maximizar a resiliência do gateway de VPN
:
Ativo/em espera
Ativo/ativo
Failover do ExpressRoute
Gateways com redundância de zona
Descrever o Azure ExpressRoute
O Azure ExpressRoute permite que você estenda suas redes locais para a nuvem da
Microsoft em uma conexão privada com a ajuda de um provedor de conectividade.
Recursos e benefícios do ExpressRoute
Conectividade com os serviços de nuvem da Microsoft em todas as regiões da região
geopolítica.
•
Conectividade global com os serviços da Microsoft em todas as regiões com o Alcance Global
do ExpressRoute.
•
Roteamento dinâmico entre sua rede e a Microsoft por meio do BGP (Border Gateway
Protocol).
•
Redundância interna em cada local de emparelhamento para proporcionar maior
confiabilidade.
•
Modelos de conectividade do ExpressRoute
O ExpressRoute dá suporte a quatro modelos que podem ser usados para conectar a rede
Página 17 de AZ-900

O ExpressRoute dá suporte a quatro modelos que podem ser usados para conectar a rede
local à Microsoft Cloud:
• Colocação do CloudExchange
• Conexão Ethernet ponto a ponto
• Conexão qualquer para qualquer
• Direto de sites do ExpressRoute
Descrever o DNS do Azure
O DNS do Azure é um serviço de hospedagem para domínios DNS que fornece a resolução
de nomes usando a infraestrutura do Microsoft Azure.
Benefícios do DNS do Azure
O DNS do Azure usa o escopo e a escala do Microsoft Azure para proporcionar inúmeros
benefícios, incluindo:
• Confiabilidade e desempenho
• Segurança
• Facilidade de uso
• Personalizar redes virtuais
• Registros de alias
Descrever os serviços do armazenamento do Azure
MÓDULO III
Descrever as contas de armazenamento do Azure
Uma conta de armazenamento fornece um namespace exclusivo para os dados do
Armazenamento do Azure que podem ser acessados de qualquer lugar do mundo por HTTP
ou HTTPS. Os dados nesta conta são seguros, altamente disponíveis, duráveis e
maciçamente escalonáveis.
Veja abaixo uma lista de opções de redundância que serão abordadas posteriormente neste
módulo:
• LRS (armazenamento com redundância local)
• Armazenamento com redundância geográfica (GRS)
• RA-GRS (armazenamento com redundância geográfica com acesso de leitura)
• ZRS (armazenamento com redundância de zona)
• Armazenamento com redundância de zona geográfica (GZRS)
• RA-GZRS (armazenamento com redundância de zona geográfica com acesso de leitura)
Pontos de extremidade da conta de armazenamento
Um dos benefícios de usar uma Conta de Armazenamento do Azure é ter um namespace
exclusivo no Azure para seus dados.
Serviço de armazenamento Ponto de extremidade
Armazenamento de Blobs https://<storage-account-name>.blob.core.windows.net
Data Lake Storage Gen2 https://<storage-account-name>.dfs.core.windows.net
Arquivos do Azure https://<storage-account-name>.file.core.windows.net
Armazenamento de Filas https://<storage-account-name>.queue.core.windows.net
Armazenamento de Tabelas https://<storage-account-name>.table.core.windows.net
Descrever a redundância de armazenamento do Azure
A redundância garante que sua conta de armazenamento atenda às suas metas de
disponibilidade e durabilidade mesmo diante de falhas.
Redundância na região primária
Os dados em uma conta de Armazenamento do Azure são sempre replicados três vezes na
região primária.
O Armazenamento do Azure oferece duas opções para a replicação dos dados na região
primária: LRS (armazenamento com redundância local) e ZRS (armazenamento com
redundância de zona).
Página 18 de AZ-900

redundância de zona).
Armazenamento com redundância local
O LRS replica seus dados três vezes em um único data center na região primária. O LRS
oferece pelo menos 11 noves de durabilidade (99,999999999%) dos objetos em um
determinado ano.
O LRS é a opção de redundância de menor custo e oferece a menor durabilidade em
comparação com outras opções. O LRS protege seus dados contra falhas de unidade e rack
do servidor.
No entanto, caso ocorra um desastre no data center, como um incêndio ou uma inundação,
todas as réplicas de uma conta de armazenamento que use o LRS poderão ser perdidas ou
se tornarem irrecuperáveis.
Para atenuar esse risco, a Microsoft recomenda usar o armazenamento com redundância de
zona (ZRS), o armazenamento com redundância geográfica (GRS) ou o armazenamento com
redundância de zona geográfica (GZRS).
Armazenamento com redundância de zona
Em regiões habilitadas como zonas de disponibilidade, o ZRS (armazenamento com
redundância de zona) replica os dados do Armazenamento do Azure de maneira síncrona
em três zonas de disponibilidade do Azure na região primária. O ZRS oferece durabilidade
para objetos de dados do Armazenamento do Azure de, pelo menos, 12 noves
(99,9999999999%) em um dado ano.
Redundância em uma região secundária
Para aplicativos que exigem alta durabilidade, você pode optar por também copiar os dados
em sua conta de armazenamento para uma região secundária que esteja a centenas de
quilômetros de distância da região primária.O Armazenamento do Azure oferece duas
opções para copiar seus dados em uma região secundária:
GRS (armazenamento com redundância geográfica) e GZRS (armazenamento com
redundância de zona geográfica). O GRS é semelhante à execução do LRS em duas regiões, e
o GZRS é semelhante à execução de ZRS na região primária e LRS na região secundária.
Por padrão, os dados na região secundária não ficam disponíveis para acesso de leitura ou
gravação, a menos que haja um failover na região secundária.
Armazenamento com redundância geográfica
O GRS copia seus dados de maneira síncrona três vezes em um único local físico na região
primária usando LRS. Em seguida, ele copia os dados de maneira assíncrona em um único
local físico na região secundária
(o par da região) usando LRS. O GRS oferece durabilidade para objetos de dados do
Armazenamento do Azure de, pelo menos, 16 noves (99,99999999999999%) em um dado
ano.
Armazenamento com redundância de zona geográfica
O GZRS combina a alta disponibilidade fornecida pela redundância entre zonas de
disponibilidade com a proteção contra interrupções regionais fornecidas pela replicação
geográfica.
Os dados em uma conta de armazenamento GZRS são copiados entre três zonas de
disponibilidade do Azure na região primária (semelhante ao ZRS) e são replicados em uma
região geográfica secundária usando LRS para proteção contra desastres regionais
. A Microsoft recomenda o uso do GZRS para aplicativos que exigem consistência,
durabilidade e disponibilidade máximas, excelente desempenho e resiliência para
recuperação de desastres.
Descrever os serviços do armazenamento do Azure
A plataforma de Armazenamento do Microsoft Azure inclui os seguintes serviços de dados:
• • Blobs do Azure: um repositório de objetos altamente escalonável para texto e dados
binários. Ela também inclui suporte para análise de Big Data por meio do Data Lake Storage
Gen2.
•

• Arquivos do Azure: compartilhamentos de arquivos gerenciados para implantações locais e
Página 19 de AZ-900

Arquivos do Azure: compartilhamentos de arquivos gerenciados para implantações locais e
em nuvem.
•
Filas do Azure: um armazenamento de mensagens para um sistema de mensagens confiável
entre componentes do aplicativo.
•
• Azure Disks: volumes de armazenamento em nível de bloco para VMs do Azure.
• Tabelas do Azure: opção de tabela NoSQL para dados estruturados e não relacionais.
Benefícios do Armazenamento do Azure
Durável e altamente disponível
.
Seguro e escalonáve,lAcessível,gerenciado
.
Blobs do Azure
O armazenamento de Blobs do Azure é uma solução de armazenamento de objetos para a
nuvem. Ele pode armazenar grandes quantidades de dados, como texto ou dados binários.
O armazenamento de Blobs do Azure não é estruturado, o que significa que não há
nenhuma restrição quanto aos tipos de dados que ele pode armazenar. O armazenamento
de Blobs pode gerenciar milhares de carregamentos simultâneos, grandes quantidades de
dados de vídeo, arquivos de log em constante crescimento e pode ser acessado de qualquer
lugar com uma conexão com a Internet.
O armazenamento de Blobs é ideal para:
• Fornecimento de imagens ou de documentos diretamente a um navegador.
• Armazenamento de arquivos para acesso distribuído.
• Transmissão por streaming de áudio e vídeo.
Armazenamento de dados de backup e restauração, recuperação de desastres e
arquivamento.
•
• Armazenamento de dados para análise por um serviço local ou hospedado no Azure.
Acessar o Armazenamento de Blobs
Os objetos no armazenamento de blobs podem ser acessados de qualquer lugar do mundo
por meio de
HTTP ou HTTPS.
Camadas do Armazenamento de Blobs
s camadas de acesso disponíveis incluem:
Camada de acesso quente: otimizada para armazenar dados que são acessados com
frequência (por exemplo, imagens de seu site).
•
Camada de acesso esporádico: otimizada para dados acessados com menos frequência e
armazenados por pelo menos 30 dias (por exemplo, faturas de seus clientes).
•
Camada de acesso frio: otimizada para armazenamento de dados acessados com pouca
frequência e armazenados por pelo menos 90 dias.
•
Camada de acesso aos arquivos: adequada para dados acessados raramente e armazenados
por pelo menos 180 dias, com requisitos de latência flexíveis (por exemplo, backups de longo
prazo).(
•

armazena dados offline
)
Arquivos do Azure
O armazenamento dos Arquivos do Azure oferece compartilhamento de arquivo totalmente
gerenciado na nuvem e acessível por meio do protocolo
SMB ou NFS
(Network File System) padrão do setor.
Filas do Azure
O Armazenamento de Filas do Azure é um
serviço usado para armazenar grandes quantidades de mensagens.
Após o armazenamento, você pode acessar as mensagens em qualquer lugar do mundo por
meio de chamadas autenticadas usando
HTTP ou HTTPS.
Página 20 de AZ-900

HTTP ou HTTPS.
Discos do Azure
O armazenamento em disco do Azure ou o os discos gerenciados do Azure
são volumes de armazenamento em nível de bloco gerenciados pelo Azure para serem
usados com VMs do Azure.
Conceitualmente, eles são iguais a um disco físico, mas são virtualizados, oferecendo maior
resiliência e disponibilidade do que um disco físico. Com discos gerenciados, você só precisa
provisionar o disco e deixar que o Azure cuide do resto.
Tabelas do Azure
O Armazenamento de Tabelas do Microsoft Azure armazena grandes quantidades de dados
estruturados.
As tabelas do Azure são um repositório de dados NoSQL que aceita chamadas autenticadas
de dentro e de fora da nuvem do Azure. Isso permite que você use tabelas do Azure para
criar sua solução híbrida ou de várias nuvens e ter seus dados sempre disponíveis. As
tabelas do Azure são ideais para armazenar dados estruturados não relacionais.
Identificar as opções de migração de dados do Azure
Migrações para Azure
O Migrações para Azure é um serviço que ajuda você a migrar de um ambiente local para a
nuvem. O Migrações para Azure funciona como um hub para ajudar você a gerenciar a
avaliação e a migração do datacenter local para o Azure. Elas fornecem o seguinte:
Plataforma de migração unificada: Um único portal para iniciar, executar e acompanhar sua
migração para o Azure.
•
Variedade de ferramentas: Uma variedade de ferramentas para avaliação e migração. As
ferramentas das Migrações para Azure incluem itens como Migrações para Azure: descoberta
e avaliação. Além de Migrações para Azure: ferramenta de Migração do Servidor. As
Migrações para Azure também integram-se a outros serviços do Azure e a outras ferramentas,
bem como com ofertas de ISVs (fornecedores independentes de software).
•

Avaliação e migração: no hub do Migrações para Azure, você pode avaliar e migrar sua
infraestrutura local para o Azure.
•
Ferramentas integradas
Além de trabalhar com ferramentas de ISVs, o hub do Migrações para Azure também inclui
as seguintes ferramentas para ajudar na migração:
Migrações para Azure: Descoberta e avaliação. Descubra e avalie servidores locais em
execução
•
• Migrações para Azure: Migração de Servidor. Migre VMs.
Assistente de Migração de Dados. O Assistente de Migração de Dados é uma ferramenta
autônoma criada para avaliar SQL Servers. Ele ajuda a identificar possíveis problemas que
bloqueiam a migração.
•

Serviço de Migração de Banco de Dados do Azure. Migre bancos de dados locais para VMs do
Azure executando SQL Server, Banco de Dados SQL do Azure ou Instâncias Gerenciadas de
SQL.
•

Assistente de Migração do Serviço de Aplicativo do Azure. O Assistente de Migração do
Serviço de Aplicativo do Azure é uma ferramenta autônoma para avaliar sites locais para
migração para o Serviço de Aplicativo do Azure.
•

Azure Data Box. Use os produtos Azure Data Box offline para mover grandes quantidades de
dados offline para o Azure.
•
Azure Data Box
O Azure Data Box
é um serviço de migração física que ajuda a transferir grandes quantidades de dados de
maneira rápida, barata e confiável.
A transferência de dados segura é acelerada com o envio de um dispositivo de
armazenamento Data Box proprietário que tem uma capacidade máxima de
armazenamento utilizável de 80 terabytes. O Data Box é transportado entre o datacenter
por meio de uma empresa regional. Uma caixa robusta protege o Data Box contra danos
Página 21 de AZ-900

por meio de uma empresa regional. Uma caixa robusta protege o Data Box contra danos
durante o transporte.
Identificar as opções de movimentação de arquivos do Azure
AzCopy
O AzCopy é um utilitário de linha de comando que
você pode usar para copiar blobs ou arquivos de/para uma conta de armazenamento
. Com o AzCopy, você pode carregar arquivos, baixar arquivos, copiar arquivos entre contas
de armazenamento e até mesmo sincronizar arquivos. O AzCopy pode até mesmo ser
configurado para trabalhar com outros provedores de nuvem para ajudar a mover arquivos
entre nuvens.
Gerenciador de Armazenamento do Azure
O Gerenciador de Armazenamento do Azure
é um aplicativo autônomo que fornece uma interface gráfica para gerenciar arquivos e blobs
em sua Conta do Armazenamento do Azure.
Sincronização de Arquivos do Azure
A Sincronização de Arquivos do Azure
é uma ferramenta que permite centralizar seus compartilhamentos de arquivos no serviço
Arquivos do Azure e manter a flexibilidade, o desempenho e a compatibilidade de um
servidor de arquivos do Windows.
Descrever a identidade, o acesso e a segurança do Azure
MÓDULO IV
Descrever os serviços de diretório do Azure
O Microsoft Entra ID
é um serviço de diretório que permite que você faça login e acesse tanto os aplicativos de
nuvem da Microsoft quanto os aplicativos de nuvem que você desenvolver.
O Microsoft Entra ID também pode ajudar você a manter sua implantação do Active
Directory local.
Em ambientes locais, o Active Directory em execução no Windows Server fornece um
serviço de gerenciamento de identidade e acesso gerenciado pela sua organização. O
Microsoft Entra ID é a solução de gerenciamento de identidade e acesso baseada em nuvem
da Microsoft. Com o Microsoft Entra ID, você controla as contas de identidade, mas a
Microsoft garante que o serviço esteja disponível globalmente. Se você já trabalhou com o
Active Directory, não irá estranhar o Microsoft Entra ID.
Quando você protege identidades locais com o Active Directory, a Microsoft não monitora
tentativas de conexão. Quando você conecta o Active Directory ao Microsoft Entra ID, a
Microsoft pode ajudar na sua proteção ao detectar tentativas de login suspeitas sem custo
adicional. Por exemplo, o Microsoft Entra ID pode detectar tentativas de login provenientes
de locais inesperados ou dispositivos desconhecidos.
O que faz o Microsoft Entra ID?
• Autenticação: inclui verificar a identidade para acessar aplicativos e recursos.
Logon único: o SSO (logon único) permite que você se lembre apenas de um nome de usuário
e uma senha para acessar vários aplicativos.
•
Gerenciamento de aplicativos: Você pode gerenciar seus aplicativos de nuvem e locais usando
o Microsoft Entra ID.
•
Gerenciamento de dispositivos: Além de seu uso com as contas individuais de uma pessoa, o
Microsoft Entra ID dá suporte ao registro de dispositivos.
•
Posso conectar meu AD local com o Microsoft Entra ID?
Se tivesse um ambiente local executando o Active Directory e uma implantação de nuvem
usando o Microsoft Entra ID, você precisaria manter dois conjuntos de identidade. No
entanto, você pode conectar o Active Directory ao Microsoft Entra ID e possibilitar uma
experiência de identidade consistente entre a nuvem e o local.
Página 22 de AZ-900

experiência de identidade consistente entre a nuvem e o local.
Um dos métodos de conexão entre o Microsoft Entra ID e seu AD local é o uso do Microsoft
Entra Connect. O Microsoft Entra Connect sincroniza as identidades do usuário entre o
Active Directory local e o Microsoft Entra ID. O Microsoft Entra Connect sincroniza
alterações entre os dois sistemas de identidade, de forma que você possa usar recursos
como o SSO, a autenticação multifator e a redefinição de senha por autoatendimento em
ambos.
O que é Microsoft Entra Domain Services?
O Microsoft Entra Domain Services é um serviço que
fornece serviços de domínio gerenciado, como ingresso no domínio, política de grupo,
protocolo de acesso leve a diretórios (LDAP) e autenticação Kerberos/NTLM.
Assim como o Microsoft Entra ID permite que você use serviços de diretório sem precisar
manter uma infraestrutura que os sustente, com o Microsoft Entra Domain Services você
obtém o benefício dos serviços de domínio sem precisar implantar, gerenciar ou aplicar
patches nos controladores de domínio (DCs) na nuvem.
Como funciona o Microsoft Entra Domain Services?
Ao criar um domínio gerenciado do Microsoft Entra Domain Services, você define um
namespace exclusivo. Esse namespace é o nome de domínio. Dois controladores de domínio
do Windows Server são então implantados na região do Azure que você selecionou. Essa
implantação de DCs é conhecida como conjunto de réplicas.
Você não precisa gerenciar, configurar nem atualizar esses DCs. A plataforma do Azure
manipula os DCs como parte do domínio gerenciado, incluindo backups e a criptografia em
repouso usando o Azure Disk Encryption.
As informações são sincronizadas?
Um domínio gerenciado é configurado para executar uma sincronização unidirecional do
Microsoft Entra ID para o Microsoft Entra Domain Services.
Descrever os métodos de autenticação do Azure
Autenticação é o processo de estabelecer a identidade de uma pessoa, um serviço ou um
dispositivo.
Ela requer que a pessoa, o serviço ou o dispositivo forneça algum tipo de credencial para
provar quem são.A autenticação é como apresentar a identidade quando você está
viajando. Ela não confirma que você tem a passagem, só prova que você é quem diz ser. O
Azure dá suporte a vários métodos de autenticação, incluindo senhas padrão, SSO (logon
único), MFA (autenticação multifator) e métodos sem senha.
O que é o logon único?
O SSO (logon único)
permite que um usuário entre uma vez e use essa credencial para acessar vários recursos e
aplicativos de provedores diferentes
. Para que o SSO funcione, os diferentes aplicativos e provedores devem confiar no
autenticador inicial.
O que é autenticação multifator
?
A autenticação multifator é o
processo de solicitar a um usuário uma forma (ou um fator) adicional de identificação
durante o processo de entrada.
A MFA ajuda a proteger contra uma exposição de senha em situações em que a senha tenha
sido comprometida, mas o segundo fator não.
Esses elementos se enquadram em três categorias:
• Algo que o usuário saiba– essa pode ser uma pergunta de desafio.
• Algo que o usuário tenha – pode ser um código enviado para o telefone celular do usuário.
Algo que o usuário seja – normalmente é algum tipo de propriedade biométrica, como a
leitura de impressão digital ou reconhecimento facial.
•

Página 23 de AZ-900

leitura de impressão digital ou reconhecimento facial.
O que é a autenticação sem senha?
Os métodos de autenticação sem senha são mais convenientes porque a senha é removida
e substituída por algo que você tenha, além de algo que você seja ou saiba.
Cada organização tem necessidades diferentes de autenticação. O Azure global e o Azure
Government da Microsoft oferecem as três seguintes opções de autenticação sem senha
que se integram ao Microsoft Entra ID:
• Windows Hello para Empresas (
O Windows Hello para Empresas é ideal para operadores de informação que têm seu
próprio PC Windows.
Credenciais biométricas e de PIN
estão diretamente ligadas ao computador do usuário, o que impede o acesso de quem
não seja o proprietário.
)
• Aplicativo Microsoft Authenticator(
Você também pode permitir que o telefone do funcionário se torne um método de
autenticação sem senha. Talvez você já esteja usando o
Aplicativo Microsoft Authenticator
como uma opção conveniente de autenticação multifator, somada a uma senha. Você
também pode usar o aplicativo Authenticator como uma opção sem senha.
)
• Chaves de segurança FIDO2 (
A FIDO permite que usuários e organizações aproveitem o padrão para entrar nos
recursos sem usar nome de usuário nem senha, usando uma
chave de segurança externa ou uma chave de plataforma incorporada a um dispositivo
.
)
Descrever as identidades externas do Azure
Uma identidade externa é uma pessoa, um dispositivo, um serviço etc. que está fora da sua
organização.
colaboração B2B (Business to business)
–
Colabore com usuários externos deixando que eles usem a identidade preferida para entrar
nos aplicativos Microsoft ou em outros aplicativos empresariais
Conexão direta de B2B
– estabeleça uma relação de confiança mútua e de duas vias com outra organização do
Microsoft Entra para colaboração contínua.
Microsoft Azure Active Directory entre empresa e cliente (B2C): publique aplicativos SaaS
modernos ou aplicativos desenvolvidos sob medida (excluindo aplicativos da Microsoft) para
consumidores e clientes, enquanto usa o Azure AD B2C para o gerenciamento de identidade e
acesso.
•

Descrever o acesso condicional do Azure
O Acesso Condicional é uma f
erramenta que o Microsoft Entra ID usa para permitir (ou negar) o acesso a recursos
baseados em sinais de identidade
. Esses sinais incluem quem é o usuário, onde ele está e de qual dispositivo está solicitando
acesso.
Quando posso usar o acesso condicional?
O acesso condicional é útil quando você precisa:
Exija a MFA (autenticação multifator) para acessar um aplicativo, dependendo da função, da
localização ou da rede do solicitante. Por exemplo, você pode exigir a MFA para
administradores, mas não para usuários regulares ou pessoas que se conectam de fora da rede
•

Página 24 de AZ-900

administradores, mas não para usuários regulares ou pessoas que se conectam de fora da rede
corporativa.
Exigir acesso a serviços somente por meio de aplicativos cliente aprovados. Por exemplo, você
pode limitar quais aplicativos de email podem se conectar ao serviço de email.
•
Exigir que os usuários acessem seu aplicativo somente de dispositivos gerenciados. Um
dispositivo gerenciado é um dispositivo que atende os padrões de segurança e conformidade.
•
Bloquear o acesso de fontes não confiáveis, como o acesso de locais desconhecidos ou
inesperados.
•
Descrever o controle de acesso baseado em função do Azure
O princípio de privilégios mínimos diz que você só deve conceder acesso até o nível
necessário para concluir uma tarefa
Portanto, se você contratar um novo engenheiro e adicioná-lo ao grupo do RBAC do Azure
para engenheiros,
ele obterá automaticamente o mesmo acesso que os outros engenheiros do mesmo grupo
do RBAC do Azure.
Da mesma forma, se você adicionar outros recursos e apontar o RBAC do Azure para eles,
todos nesse grupo do RBAC do Azure vão ter as permissões nos novos recursos, bem como
nos recursos existentes.
Descreva o modelo de Confiança Zero
A Confiança Zero
é um modelo de segurança que pressupõe o pior cenário e protege os recursos com essa
expectativa.
A Confiança Zero pressupõe uma violação desde o início e verifica cada solicitação como se
ela tivesse sido originada em uma rede não controlada.que se baseia nestes princípios
orientadores:
Verificar de modo explícito – sempre autentique e autorize com base em todos os pontos de
dados disponíveis.
•

Usar o acesso com o mínimo de privilégios – limite o acesso do usuário com JIT/JEA (Just-In-
Time e Just-Enough-Access), políticas adaptáveis baseadas em risco e proteção de dados.

•
Pressupor a violação – minimize o raio de alcance e segmente o acesso. Verifique a
criptografia de ponta a ponta. Use a análise para obter visibilidade, promover a detecção de
ameaças e aprimorar as defesas.
•

Descrever a defesa em profundidade
Uma estratégia de
defesa em profundidade usa uma série de mecanismos para reduzir o avanço de um ataque
que busca obter acesso não autorizado aos dados.
Camadas da defesa em profundidade
Você pode visualizar a defesa em profundidade como um conjunto de camadas, com os
dados a serem protegidos no centro e todas as outras camadas funcionando para proteger
essa camada de dados central.
Cada camada fornece proteção, de modo que se uma camada for violada, uma camada
seguinte já estará em vigor para impedir a exposição adicional. Essa abordagem elimina a
dependência de qualquer camada única de proteção. Ela desacelera um ataque e fornece
informações de alerta sobre as quais as equipes de segurança podem agir, automática ou
manualmente.
Aqui está uma breve visão geral da função de cada camada:
A camada de segurança física é a primeira linha de defesa para proteger o hardware de
computação no datacenter.
•
A camada de identidade e acesso controla o acesso à infraestrutura e ao controle de
alterações.
•
A camada de perímetro usa a proteção contra DDoS (ataque de negação de serviço
distribuído) para filtrar ataques em grande escala antes que eles possam causar uma negação
de serviço para os usuários.
•

• A camada de rede limita a comunicação entre recursos por meio de controles de acesso e
Página 25 de AZ-900

A camada de rede limita a comunicação entre recursos por meio de controles de acesso e
segmentação.
•
• A camada de computação protege o acesso a máquinas virtuais.
A camada de aplicativo ajuda a garantir que os aplicativos estejam seguros e livres de
vulnerabilidades de segurança.
•
A camada de dados controla o acesso aos dados corporativos e do cliente que você precisa
proteger.
•
Descrever o Microsoft Defender para Nuvem
O Defender para Nuvem é uma
ferramenta de monitoramento para gerenciamento da postura de segurança e proteção
contra ameaças.
Proteção em todos os lugares em que você está implantado
Como o Defender para Nuvem é um serviço nativo do Azure, muitos serviços do Azure são
monitorados e protegidos sem a necessidade de qualquer implantação. No entanto, se você
também tiver um datacenter local ou estiver operando em outro ambiente de nuvem, o
monitoramento dos serviços do Azure poderá não fornecer uma visão completa da sua
situação de segurança.
Proteções nativas do Azure
O Defender para Nuvem ajuda a detectar ameaças em:
• Serviços PaaS do Azure – detecte ameaças que tenham como alvo serviços do Azure,
Serviços de dados do Azure – o Defender para Nuvem inclui recursos que ajudam a classificar
automaticamente os dados no SQL do Azure.
•
• Redes – o Defender para Nuvem ajuda a limitar a exposição a ataques de força bruta.
Proteja seus recursos híbridos
Além de defender seu ambiente do Azure,
você pode adicionar os recursos do Defender para Nuvem em seu ambiente de nuvem
híbrido para proteger seus servidores que não sejam Azure
. Para ajudá-lo a se concentrar no que é mais importante, você obterá inteligência contra
ameaças personalizada e alertas priorizados de acordo com seu ambiente específico.
Recursos do Defender em execução em outras nuvens
O Defender para Nuvem também pode proteger recursos em outras nuvens (como AWS e
GCP).
• Os recursos do CSPM do Defender para Nuvem se estendem aos seus recursos da AWS.
O Microsoft Defender para Contêineres estende a detecção de ameaças de contêiner e as
defesas avançadas para os clusters do Amazon EKS no Linux.
•
O Microsoft Defender para Servidores adiciona proteções avançadas e detecção de ameaças
às instâncias do EC2 no Windows e no Linux.
•
Avaliar, proteger e defender
O Defender para Nuvem preenche três necessidades vitais à medida que você gerencia a
segurança de seus recursos e cargas de trabalho locais e na nuvem:
Avaliação contínua – Conheça sua postura de segurança. Identifique e rastreie
vulnerabilidades.
•
• Proteger – Proteja recursos e serviços com o Azure Security Benchmark.
• Defender – Detecte e resolva ameaças a recursos, cargas de trabalho e serviços.
Descrever o gerenciamento e a governança do Azure
Descrever o gerenciamento de custos no Azure MÓDULO I
Esse custo OpEx pode ser impactado por muitos fatores. Alguns dos fatores impactantes
são:
• Tipo de recurso
• Consumo
• Manutenção
• Geografia(
O custo de energia, mão-de-obra, impostos e taxas variam dependendo da
Página 26 de AZ-900

O custo de energia, mão-de-obra, impostos e taxas variam dependendo da
localização.
)
• Tipo de assinatura
• Azure Marketplace
Comparar as calculadoras de Preços e de Custo Total de Propriedade
Calculadora de preços
A calculadora de preços foi projetada para fornecer um custo estimado para
provisionamento de recursos no Azure
Calculadora de TCO
A calculadora de TCO foi projetada para ajudá-lo a comparar os custos para executar uma
infraestrutura local em comparação com uma infraestrutura de Nuvem do Azure.
Descrever a ferramenta de Gerenciamento de Custos da Microsoft
O que é o Gerenciamento de Custo?
O Gerenciamento de Custos fornece a capacidade de verificar rapidamente os custos de
recursos do Azure, criar alertas com base nos gastos com recursos e criar orçamentos que
podem ser usados para automatizar o gerenciamento de recursos.
A análise de custo é um subconjunto do Gerenciamento de Custos que fornece um visual
rápido para seus custos do Azure.
Usando a análise de custo, você pode exibir rapidamente o custo total de várias maneiras
diferentes, incluindo por ciclo de cobrança, região, recurso e assim por diante.
Alertas de custo
Os alertas de custo fornecem um único local para verificar rapidamente todos os diferentes
tipos de alerta que podem aparecer no serviço de Gerenciamento de Custos. Os três tipos
de alertas que podem aparecer são:
• Alertas de orçamento
• Alertas de crédito
• Alertas de cota de gastos do departamento.
Orçamentos
Um orçamento é onde você define um limite de gastos para o Azure.
Descrever a finalidade das tags
Tags de recurso são outra maneira de organizar recursos. Tags fornecem informações
adicionais, ou metadados, a respeito de seus recursos
Descrever os recursos e as ferramentas de governança e conformidade no Azure MÓDULO II
Descrever a finalidade do Microsoft Purview
O Microsoft Purview é uma família de soluções de governança, risco e conformidade de
dados que ajuda você a obter uma única exibição unificada em seus dados.
O Microsoft Purview coleta informações sobre seus dados locais, multinuvem e software
como serviço.
Com o Microsoft Purview, você pode se manter atualizado sobre seu cenário de dados
graças a:
• Descoberta de dados automatizada
• Classificação de dados confidenciais
• Linhagem de dados de ponta a ponta
Duas áreas de solução principais compreendem o Microsoft Purview:
risco e conformidade
e
governança unificada de dados
.
Soluções de risco e conformidade do Microsoft Purview
R
Página 27 de AZ-900

R
ecursos do Microsoft 365 como um componente principal das soluções de risco e
conformidade do Microsoft Purview.
Microsoft Teams, OneDrive e Exchange são apenas alguns dos serviços do Microsoft 365
que o Microsoft Purview usa para ajudar a gerenciar e monitorar seus dados.
Governança de dados unificada
O Microsoft Purview tem soluções robustas e unificadas de governança de dados que
ajudam a gerenciar seus dados locais, multinuvem e de software como serviço.
Descrever a finalidade do Azure Policy
O Azure Policy é um serviço do Azure que permite criar, atribuir e gerenciar políticas que
controlam ou auditam os recursos.
Essas políticas impõem regras diferentes sobre as configurações dos recursos, de modo que
essas configurações permaneçam em conformidade com os padrões corporativos.
O que são iniciativas do Azure Policy?
Uma iniciativa do Azure Policy é uma forma de agrupar políticas relacionadas.
A definição de iniciativa contém todas as definições de política para ajudar a acompanhar
seu estado de conformidade para atingir uma meta maior.
Descrever a finalidade dos bloqueios de recursos
Um bloqueio de recurso impede que os recursos sejam excluídos ou alterados
acidentalmente.
Tipos de Bloqueios de Recursos
Há dois tipos de bloqueios de recursos, um que impede que os usuários excluam e outro
que impede que os usuários alterem ou excluam um recurso.
Descrever a finalidade do portal de Confiança do Serviço
O Portal de Confiança do Serviço da Microsoft é um local que oferece acesso a vários
conteúdos, ferramentas e outros recursos sobre práticas de segurança, privacidade e
conformidade da Microsoft.
Descrever recursos e ferramentas para gerenciar e implantar recursos do Azure MÓDULO III
Descrever ferramentas para interagir com o Azure
• Portal do Azure
• Azure PowerShell
• CLI (Interface de Linha de Comando) do Azure
O que é o portal do Azure?
O portal do Azure é um console unificado baseado na Web que fornece uma alternativa às
ferramentas de linha de comando.
Com o portal do Azure, você pode gerenciar sua assinatura do Azure usando uma interface
gráfica do usuário. É possível:
Criar, gerenciar e monitorar tudo, desde aplicativos Web simples até implantações de nuvem
complexas
•
• Criar dashboards personalizados para uma exibição organizada de recursos
• Configurar opções de acessibilidade para uma experiência ideal
Azure Cloud Shell
O Azure Cloud Shell é uma ferramenta de shell baseada em navegador que permite criar,
configurar e gerenciar recursos do Azure usando um shell.
O Azure Cloud Shell dá suporte ao Azure PowerShell e à CLI (Interface de Linha de Comando)
do Azure, que é um shell bash.
O que é o Azure PowerShell?
O Azure PowerShell é um shell com o qual desenvolvedores, DevOps e profissionais de TI
podem executar comandos chamados command-lets (cmdlets)
. Esses comandos chamam a API REST do Azure para executar tarefas de gerenciamento no
Azure. Os cmdlets podem ser executados independentemente para lidar com alterações
Página 28 de AZ-900

Azure. Os cmdlets podem ser executados independentemente para lidar com alterações
pontuais ou podem ser combinados para ajudar a orquestrar ações complexas como:
A configuração de rotina, desmontagem e manutenção de um único recurso ou de vários
recursos conectados.
•
A implantação de uma infraestrutura inteira, que pode conter dezenas ou centenas de
recursos, a partir de código imperativo.
•
O que é a CLI do Azure?
A CLI do Azure é funcionalmente equivalente ao Azure PowerShell, com a principal diferença
sendo a sintaxe dos comandos.
Embora o Azure PowerShell use comandos do PowerShell, a CLI do Azure usa comandos
Bash.
Descrever a finalidade do Azure Arc
O Azure Arc simplifica a governança e o gerenciamento fornecendo uma plataforma de
gerenciamento local e de várias nuvens consistentes.
O Azure Arc é uma solução da Microsoft que permite gerenciar recursos de TI que estão fora do
Azure — como servidores locais (on-premises), outros datacenters ou até em nuvens de terceiros
(AWS, Google Cloud) — como se eles estivessem dentro do Azure.
Descrever o Azure Resource Manager e os modelos ARM do Azure
O ARM (Azure Resource Manager) é o serviço de implantação e gerenciamento do Azure.
Ele fornece uma camada de gerenciamento que permite que você crie, atualize e exclua
recursos em sua conta do Azure.
Sempre que você fizer qualquer coisa com seus recursos do Azure, o ARM estará envolvido.
Benefícios do Azure Resource Manager
Com o Azure Resource Manager, você pode:
Gerencie sua infraestrutura por meio de modelos declarativos em vez de scripts. Um modelo
do Resource Manager é um arquivo JSON que define o que você deseja implantar no Azure.
•
Implante, gerencie e monitore todos os recursos para sua solução como um grupo, em vez de
lidar com esses recursos individualmente.
•
Implante novamente sua solução ao longo do ciclo de vida de desenvolvimento e tenha a
certeza de que seus recursos são implantados em um estado consistente.
•
• Defina as dependências entre os recursos para que eles sejam implantados na ordem correta.
Aplique o controle de acesso a todos os serviços porque o RBAC é integrado nativamente à
plataforma de gerenciamento.
•
• Aplique marcas aos recursos
• Esclareça a cobrança da sua organização exibindo os custos de um grupo de recursos
Infraestrutura como código
A
infraestrutura como código é um conceito em que você gerencia sua infraestrutura como
linhas de código. Em um nível introdutório, é como usar o Azure Cloud Shell, o Azure
PowerShell ou a CLI do Azure para gerenciar e configurar seus recursos.
À medida que você fica mais confortável na nuvem, você pode usar a infraestrutura como
conceito de código para gerenciar implantações inteiras usando modelos e configurações
repetíveis. Os modelos do ARM e o Bicep são dois exemplos de como usar a infraestrutura
como código com o Azure Resource Manager para manter seu ambiente.
Modelos do ARM
Usando modelos do ARM, você pode descrever os recursos que deseja usar em um formato
JSON declarativo. Com um modelo do ARM, o código de implantação é verificado antes de
qualquer código ser executado.
Isso garante que os recursos sejam criados e conectados corretamente. Em seguida, o
modelo orquestra a criação desses recursos em paralelo. Ou seja, se você precisar de 50
instâncias do mesmo recurso, todas as 50 instâncias serão criadas ao mesmo tempo.
Benefícios de usar modelos do ARM
Os modelos do ARM oferecem muitos benefícios ao planejar a implantação de recursos do
Página 29 de AZ-900

Os modelos do ARM oferecem muitos benefícios ao planejar a implantação de recursos do
Azure. Alguns desses benefícios incluem:
• Sintaxe declarativa
• Resultados repetíveis
• Orquestração
• Arquivos modulares
• Extensibilidade
Bíceps
O Bicep é um idioma que usa sintaxe declarativa para implantar recursos do Azure. Um
arquivo Bicep define a infraestrutura e a configuração. Em seguida, o ARM implanta esse
ambiente com base no arquivo Bicep.
Embora semelhante a um modelo arm, que é escrito em JSON, os arquivos Bicep tendem a
usar um estilo mais simples e conciso.
Alguns benefícios do Bicep são:
• suporte para todos os tipos de recursos e versões de API
• Sintaxe simples
• Resultados repetíveis
• Orquestração
• Modularidade
Descrever as ferramentas de monitoramento no Azure MÓDULO IV
Descrever a finalidade do Assistente do Azure
O
Assistente do Azure avalia seus recursos do Azure e faz recomendações para ajudar a
melhorar a confiabilidade, a segurança e o desempenho, alcançar a excelência operacional e
reduzir os custos.
Descrever a Integridade do Serviço do Azure
O Microsoft Azure fornece uma solução de nuvem global para ajudar você a gerenciar suas
necessidades de infraestrutura, alcançar seus clientes, inovar e se adaptar rapidamente.
Conhecer o status da infraestrutura global do Azure e de seus recursos individuais pode
parecer uma tarefa assustadora. A Integridade do Serviço do Azure
ajuda você manter o controle do recurso do Azure, tanto os recursos especificamente
implantados quando o status geral do Azure.
A integridade do serviço do Azure faz isso combinando três serviços diferentes do Azure:
• • • O Status do Azure é uma visão geral do status do Azure globalmente.
• Saúde do Serviço oferece uma visão mais focada dos serviços e regiões do Azure.
O Resource Health é uma exibição personalizada dos recursos reais do Azure. Ele fornece
informações sobre a integridade de cada um de seus recursos de nuvem, como uma instância
de máquina virtual específica.
•

Descrever o Azure Monitor
O Azure Monitor
é uma plataforma para coletar dados em seus recursos, analisar esses dados, visualizar as
informações e até mesmo agir sobre os resultados
. O Azure Monitor pode monitorar recursos do Azure, seus recursos locais e até mesmo
recursos de várias nuvens, como máquinas virtuais hospedadas com um provedor de nuvem
diferente.
Azure Log Analytics (Análise de Logs do Azure)
O Azure Log Analytics é a ferramenta no portal do Azure em que você gravará e executará
consultas de log nos dados coletados pelo Azure Monitor.
Alertas do Azure Monitor
Os Alertas do Azure Monitor são uma maneira automatizada de se manter informado
quando o Azure Monitor detecta um limite sendo cruzado.
Você define as condições de alerta, as ações de notificação e, em seguida, o Azure Monitor
Página 30 de AZ-900

Você define as condições de alerta, as ações de notificação e, em seguida, o Azure Monitor
Alerts notifica quando um alerta é disparado. Dependendo da configuração, os Alertas do
Azure Monitor também podem tentar uma ação corretiva.
Application Insights
O Application Insights, um recurso do Azure Monitor, monitora seus aplicativos Web.
O Application Insights é capaz de monitorar aplicativos que estão em execução no Azure,
localmente ou em um ambiente de nuvem diferente.

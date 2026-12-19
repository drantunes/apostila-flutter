# Programação De Dispositivos Móveis

**[Apostila em PDF](./apostila-flutter.pdf)** · Versão 1.1 · Dezembro de 2026 · 267 páginas

Esta apostila do Prof. Diego Antunes (UTFPR – DAINF) acompanha sete aulas de desenvolvimento de aplicativos com Dart e Flutter. Aqui você encontra também seis projetos independentes das aulas 3 a 7. Comece pela lista de tarefas e avance para formulários, consumo de APIs, armazenamento de dados e uso da câmera.

[Introdução da apostila](#introdução-da-apostila) · [Códigos de exemplos](#códigos-de-exemplos) · [Como executar](#executar)

## Códigos de Exemplos

Demonstrações Flutter das Aulas 3–7 do Prof. Dr. Diego Antunes. Cada pasta de aula é um projeto independente. Os exemplos preservam os textos, os dados e os conceitos apresentados nos slides do professor.

| Projeto | Demonstração |
| --- | --- |
| `aula_03_dart_flutter` | Objetos `Tarefa`, `ListView.builder`, total e ícone condicional |
| `aula_04_interatividade` | Formulário de nomes, validação, rotas, estado local e ViewModel |
| `aula_05_webservices` | CRUD de produtos via HTTP e mockAPI |
| `aula_06_banco_dados` | Tema com SharedPreferences/ValueNotifier e produtos no Hive CE |
| `aula_06_pocketbase` | Mesmo catálogo de produtos com service PocketBase |
| `aula_07_recursos_nativos` | Foto, galeria e QR Code com UI chamando service |

## Demo Android da Aula 7

O projeto `aula_07_recursos_nativos` inclui estrutura Android pronta, APK de debug gerado e instruções de execução no seu README. O macOS suporta seleção de arquivos e QR Code, mas image_picker não oferece captura de foto por padrão no desktop.

## Executar

Requer Flutter SDK e a configuração da plataforma alvo (Android, Web, iOS, Android, MacOS). Ambiente usado: Flutter 3.47.2 / Dart 3.13.2.
Por exemplo:

```sh
cd aula_03_dart_flutter # ou outra pasta
flutter pub get
flutter run 
```

## Introdução da apostila

### Objetivo geral

Apresentar os fundamentos para a construção de aplicativos móveis com foco em Android e iOS usando o framework multiplataforma Flutter. Esta apostila complementa o estudo das sete aulas: cada capítulo explica conceitos, apresenta exemplos de código e conecta o assunto a decisões de um aplicativo simples.

A leitura foi pensada para quem está começando. Por isso, os exemplos são pequenos e progressivos, mas a explicação busca formar base profissional: entender por que uma decisão é tomada, quais limites ela tem e como consultar a documentação oficial quando o projeto crescer.

### Abordagem didática e projeto condutor

A apostila adota uma sequência deliberada: primeiro constrói o vocabulário, depois apresenta a mecânica e, por fim, discute consequências de engenharia. Um trecho de código nunca deve ser lido apenas como algo a copiar. A pergunta central é: **qual responsabilidade este trecho assume, que estado ele modifica e que efeito produz para o usuário?** Esse método de leitura ajuda a transferir o aprendizado para projetos diferentes dos exemplos.

Os capítulos acompanham conceitualmente um aplicativo de catálogo e cadastro de produtos, além dos exemplos de tarefas e nomes usados nas aulas. O domínio é simples para que a atenção permaneça nas decisões técnicas. Ao longo do texto, esse aplicativo ganha uma interface composta por widgets, formulário validado, navegação, carregamento de dados remotos, persistência local e acesso a recursos do dispositivo. Os exemplos não formam um repositório único pronto para produção; formam partes coerentes de uma mesma arquitetura didática.

Cada assunto é tratado em cinco movimentos:

1. **contexto**, para explicar qual problema existe antes da ferramenta;
2. **modelo mental**, para mostrar os elementos e suas relações;
3. **exemplo**, para tornar o comportamento observável;
4. **análise**, para discutir limites, alternativas e falhas;
5. **aplicação**, para transformar a leitura em uma decisão ou implementação verificável.

Essa organização também orienta o estudo autônomo. Ao terminar uma seção, você deve conseguir explicar o conceito com palavras próprias, identificar sua presença em um código existente e fazer uma pequena alteração sem depender de uma receita literal.

### Convenções dos exemplos

Os exemplos priorizam clareza e podem omitir detalhes periféricos, como imports repetidos, configuração completa de plataforma ou tratamento visual sofisticado. Quando uma simplificação não seria adequada em produção, o texto a sinaliza e apresenta o próximo nível de cuidado. Nomes em português representam o domínio do aplicativo; nomes de classes, métodos e propriedades das APIs permanecem como definidos pelo Dart, pelo Flutter e pelos packages utilizados.

Comandos e configurações dependem da versão instalada do SDK e das plataformas de destino. Antes de aplicar um trecho em projeto real, confira a documentação oficial, a versão mínima suportada e as instruções do package. Veja também o [guia oficial de packages](https://docs.flutter.dev/packages-and-plugins/using-packages). Registre cada dependência com `flutter pub add nome_do_package` na raiz do projeto. Como alternativa, inclua o package em `dependencies` no `pubspec.yaml` e execute `flutter pub get`. Alterações em Android ou iOS devem ser revisadas junto aos arquivos nativos do próprio projeto.

### Organização e roteiro das sete aulas

Esta apostila acompanha o cronograma oficial da disciplina. Os capítulos 1 a 6 seguem as Aulas 1 a 6. A Aula 7 está dividida em dois capítulos de Recursos Nativos. Estudos Futuros reúne leituras opcionais.

| Aula | Conteúdo do cronograma | Leitura na apostila |
| --- | --- | --- |
| 1 — Introdução à Programação de Aplicativos | Plataformas, linguagens de programação, abordagens de desenvolvimento e frameworks usados no mercado | Capítulo 1 |
| 2 — Interface para Aplicativos Móveis | Guidelines e exemplos, componentes de interface e layout | Capítulo 2 |
| 3 — Introdução ao Dart e Flutter | Visão geral da linguagem Dart, ambiente de desenvolvimento e visão geral de um aplicativo Flutter multiplataforma | Instalação nesta introdução e Capítulo 3 |
| 4 — Interatividade | Interação, Formulários, Navegação e Gerenciamento de Estado no Flutter | Capítulo 4 |
| 5 — Web Services | APIs, REST, JSON e comunicação assíncrona no Flutter | Capítulo 5 |
| 6 — Banco de Dados | Banco de dados online e offline específicos para aplicativos móveis | Capítulo 6 |
| 7 — Recursos Nativos | Recursos de sensores e do sistema, como Câmera | Capítulos 7 e 8 |

Na Aula 2, comece pelas decisões de interface, guidelines e componentes. Os exemplos de código desse capítulo podem ser retomados depois da apresentação de Dart e Flutter na Aula 3. Na Aula 7, câmera, galeria e QR Code conectam os recursos do sistema às práticas da disciplina.

### Como relacionar os exemplos das aulas

**Repositório com os exemplos de código das aulas**

**[https://github.com/drantunes/apostila-flutter](https://github.com/drantunes/apostila-flutter)**

As primeiras aulas usam uma TodoList para relacionar tarefa do usuário, aparência e objetos Dart. A Aula 4 usa uma lista de nomes para isolar validação, navegação e ViewModel.

**Nesta apostila, controller e ViewModel têm o mesmo sentido quando descrevem a organização da tela:** um objeto que mantém os dados e o estado apresentados, recebe ações da interface e coordena as regras e os serviços necessários. A View é a interface de widgets que mostra esses dados e encaminha ações. Essa equivalência é uma convenção didática; objetos específicos do Flutter, como `TextEditingController` e `CameraController`, controlam um campo ou recurso e não são, por si só, o ViewModel da tela.

Nas Aulas 5 e 6, o catálogo de produtos permite comparar a mesma operação em HTTP, Hive CE e PocketBase. A Aula 7 acrescenta foto, galeria e QR Code. Esses exemplos são exercícios independentes com responsabilidades semelhantes; não devem ser colados juntos como se todas as classes tivessem o mesmo contrato.

Os exemplos de produtos usam dois modelos de dados. Nas explicações conceituais, você encontrará `nome`, `preco` e, em alguns casos, um identificador numérico. Nas práticas das Aulas 5 e 6, o modelo tem os campos `id` e `name`, ambos do tipo `String`, para corresponder aos serviços usados nas aulas. As seções de prática indicam esse formato. Antes de reaproveitar um trecho, confira o modelo esperado pelo serviço: não troque `name` por `nome` nem converta `id` para número sem adaptar também a leitura e o envio dos dados.

Para estudar, leia o conceito, execute ou acompanhe o exemplo e explique o resultado antes de avançar. Ao fim de cada aula, use as questões de autoavaliação para verificar a compreensão. Os aprofundamentos permanecem disponíveis para uma segunda leitura.

### Ambiente de desenvolvimento e documentação oficial

Antes de começar a programar, é importante preparar o ambiente com calma. O Flutter depende do SDK, de uma IDE ou editor, de ferramentas de plataforma e, em muitos casos, de emuladores ou dispositivos físicos para teste.

Use a documentação oficial como referência principal:

* Instalação do Flutter: [https://docs.flutter.dev/install](https://docs.flutter.dev/install)
* Configuração do editor: [https://docs.flutter.dev/tools/editors](https://docs.flutter.dev/tools/editors)
* Ferramentas e linha de comando: [https://docs.flutter.dev/tools](https://docs.flutter.dev/tools)
* Trilha de aprendizagem oficial: [https://docs.flutter.dev/learn/pathway](https://docs.flutter.dev/learn/pathway)
* Visão geral da arquitetura: [https://docs.flutter.dev/resources/architectural-overview](https://docs.flutter.dev/resources/architectural-overview)
* Como o Flutter funciona por dentro: [https://docs.flutter.dev/resources/inside-flutter](https://docs.flutter.dev/resources/inside-flutter)

As IDEs mais comuns para iniciar são Android Studio, Visual Studio Code e IntelliJ IDEA. O Android Studio costuma ser usado para instalar SDKs Android e gerenciar emuladores; o VS Code é leve e muito usado para editar código Flutter; o IntelliJ IDEA é uma alternativa robusta para quem já trabalha no ecossistema JetBrains. Em qualquer escolha, instale as extensões oficiais de Flutter e Dart e execute `flutter doctor` para verificar pendências do ambiente.

Esta apostila não substitui a documentação. Ela organiza a aprendizagem e oferece uma base explicativa. A documentação oficial deve ser consultada sempre que houver mudança de versão, configuração de plataforma, dependência externa ou comportamento específico de Android, iOS, Web ou Desktop.

### Teste rápido: desktop, web e DartPad

A forma mais rápida de testar os primeiros aplicativos é executar no **desktop ou na web**, sem preparar um emulador de celular. Com o Flutter instalado, use `flutter run -d chrome` para web ou escolha o destino desktop listado por `flutter devices` (por exemplo, `flutter run -d macos` no macOS). Desktop exige as ferramentas de compilação do seu sistema; web costuma exigir menos preparação inicial.

Para pequenos exemplos de Dart e de interface Flutter, use o [DartPad](https://dartpad.dev/) diretamente no navegador (veja a [documentação do DartPad](https://dart.dev/tools/dartpad)), sem instalar o SDK. Ele atende exemplos compatíveis com o ambiente e as dependências disponíveis. Para câmera, sensores e plugins, confira o suporte à plataforma e use um dispositivo adequado à prática.

### Instalação passo a passo e primeira execução

O SDK do Flutter já inclui o SDK do Dart. Comece pelo [guia oficial de instalação](https://docs.flutter.dev/install), escolhendo o sistema do computador e os destinos do aplicativo. O [guia rápido pelo VS Code](https://docs.flutter.dev/install/quick) permite instalar a extensão Flutter, executar Flutter: New Project, baixar o SDK e adicioná-lo ao PATH. Reinicie o terminal após alterar o PATH. Instalar apenas a extensão do editor não substitui instalar o SDK.

No terminal, confira o ambiente:

```bash
flutter --version
flutter doctor -v
flutter devices
```

`--version` informa as versões usadas; `doctor -v` apresenta diagnósticos; `devices` lista onde o aplicativo pode executar. Resolva as pendências do destino que será usado. Uma pendência de Xcode não impede estudar Flutter Web em outro sistema operacional.

| Destino | Preparação e verificação |
| --- | --- |
| Web | Chrome ou Edge para depuração; verifique o navegador em `flutter devices` |
| Android | Android Studio, Android SDK, ferramentas de linha de comando e emulador ou aparelho com depuração USB autorizada |
| iOS | Computador macOS com Xcode e ferramentas exigidas pelo guia oficial; simulador ou iPhone preparado para desenvolvimento |
| Desktop | Ferramentas de compilação específicas de Windows, macOS ou Linux; confirme o destino no diagnóstico |

No Android, instale os componentes necessários pelo SDK Manager e crie um aparelho virtual pelo Device Manager. Se o diagnóstico indicar licenças pendentes, execute `flutter doctor --android-licenses`, leia e responda aos termos. Em dispositivo físico, confirme a autorização da depuração no próprio aparelho. O SDK Android e o SDK Flutter têm funções diferentes e ambos podem ser necessários.

Crie um projeto para a primeira prática:

```bash
flutter create tarefas_app
cd tarefas_app
flutter run -d chrome
```

Abra `lib/main.dart` e altere um texto. Use o hot reload no editor para observar o efeito. `flutter run -d <id>` seleciona outro destino listado em `flutter devices`; substitua `<id>` pelo identificador real, sem os sinais de menor e maior. Hot restart executa a inicialização Dart novamente. Depois de instalar um plugin com código nativo ou alterar manifesto, plist ou entitlements, encerre a execução e faça um novo build com `flutter run`.

`pubspec.yaml` declara dependências e recursos; `flutter pub get` resolve as dependências, e `pubspec.lock` registra as versões resolvidas. Adicione packages com `flutter pub add nome_do_package` na raiz do projeto. Em aplicativos, mantenha o lockfile no controle de versão para reproduzir o ambiente da turma.

Sem instalação local, use [DartPad](https://dartpad.dev/) para os exemplos básicos de Dart e Flutter compatíveis. A prática com câmera, banco local e plugins de plataforma requer o ambiente e o dispositivo adequados.

### Diagnóstico de problemas iniciais

| Sintoma | O que verificar |
| --- | --- |
| `flutter` não encontrado | Caminho `bin` do SDK no PATH; abra um novo terminal |
| Nenhum dispositivo | Emulador iniciado, navegador disponível ou autorização USB |
| Erro ao baixar package | Conectividade, proxy, nome do package e restrições do SDK no `pubspec.yaml` |
| Mudança de inicialização não aparece | Hot restart; configuração nativa exige novo build |
| `MissingPluginException` | Suporte do plugin ao destino e recompilação após a instalação |

O ambiente está pronto para a Aula 3 quando você consegue criar o projeto, executar uma tela, alterar um texto e explicar qual arquivo foi modificado. Consulte também a [referência de comandos Flutter](https://docs.flutter.dev/reference/flutter-cli).

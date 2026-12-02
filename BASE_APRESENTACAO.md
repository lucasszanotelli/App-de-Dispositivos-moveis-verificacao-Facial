# Notas Biométricas — Base para a apresentação

Trabalho acadêmico do IFES na área de aplicativos para dispositivos móveis. O **Notas Biométricas** é um aplicativo Flutter que gerencia anotações no próprio aparelho e usa a autenticação do iOS para controlar o acesso a uma área privada. A demonstração reúne quatro conceitos de desenvolvimento móvel: interface, persistência local, integração com recurso nativo e ciclo de vida do aplicativo.

## Problema e objetivo

Uma lista única oferece o mesmo nível de acesso a todas as anotações. O projeto propõe duas áreas no mesmo aplicativo. A tela **Minhas notas** permite abrir as anotações comuns diretamente. A área **Notas privadas** exige autenticação biométrica para cada sessão de acesso.

O objetivo acadêmico é demonstrar como um aplicativo Flutter usa Face ID ou Touch ID, conforme o aparelho, e como o resultado dessa autenticação afeta a leitura das notas, a navegação e o bloqueio da sessão. As operações funcionam no próprio dispositivo, sem cadastro, servidor ou conexão à internet durante o uso.

## O que o usuário consegue fazer

- Criar, consultar, editar e excluir notas nas duas áreas. Essas quatro operações formam o CRUD do aplicativo.
- Preencher título e conteúdo. O editor exige pelo menos um dos dois campos e pede confirmação antes de excluir. Uma nota com conteúdo e título vazio aparece como **Sem título**.
- Ver as notas mais recentes primeiro, com trecho do conteúdo e data da última alteração.
- Reabrir o aplicativo e encontrar as notas já salvas. A lista privada volta a ficar disponível após nova autenticação.
- Encerrar a sessão privada pelo botão de cadeado ou ao voltar para a tela inicial. Colocar o aplicativo em segundo plano também encerra a sessão e descarta um rascunho privado que ainda esteja no editor sem ter sido salvo.

## Tecnologias e organização do código

| Componente | Papel no trabalho | Arquivo principal |
| --- | --- | --- |
| Flutter, Dart e Material 3 | Interface, navegação, tema e lógica do app. Os componentes são localizados em português do Brasil. | `lib/main.dart` e `pubspec.yaml` |
| `NotesScreen` e `NoteEditor` | Exibem as listas e recebem as ações de criação, edição e exclusão. O mesmo editor atende as duas áreas. | `lib/screens/notes_screen.dart` e `lib/screens/note_editor.dart` |
| `NotesController` | Coordena a leitura, as alterações, o estado da sessão privada e as mensagens de erro. Usa `ChangeNotifier` para avisar a interface, que se atualiza via `AnimatedBuilder`. | `lib/controllers/notes_controller.dart` |
| `Note` | Representa cada anotação com identificador, título, conteúdo e data de atualização. Converte entre objeto Dart e dados serializáveis em JSON. | `lib/models/note.dart` |
| `local_auth` | Consulta a disponibilidade da biometria e solicita a autenticação nativa. | `lib/services/biometric_service.dart` |
| `shared_preferences` | Lê e grava localmente as duas listas de notas com `SharedPreferencesAsync`. | `lib/services/note_repository.dart` |
| Integração nativa do iOS | O projeto está configurado para iOS 15 ou posterior. A chave `NSFaceIDUsageDescription` declara o motivo do uso do Face ID. | `ios/Runner/Info.plist` e `ios/Runner.xcodeproj/project.pbxproj` |

Quando a pessoa toca em **Salvar**, o editor valida os campos e envia a nota ao controlador. O controlador pede ao repositório para gravar a lista correspondente. Após a gravação, atualiza a lista em memória e avisa a interface. As interfaces `BiometricService` e `NoteRepository` permitem testar o controlador com serviços simulados.

## Fluxo de autenticação

1. A pessoa toca em **Notas privadas** na tela inicial.
2. O serviço verifica se o aparelho pode usar biometria e se há alguma biometria disponível para autenticação.
3. O iOS apresenta a solicitação nativa. A opção `biometricOnly: true` exige biometria. A configuração `persistAcrossBackgrounding: false` faz a tentativa terminar quando o app vai para segundo plano.
4. Após sucesso, o controlador carrega a lista privada e libera a navegação. Em caso de cancelamento, resultado recusado ou erro, a área continua bloqueada e o app pode exibir uma mensagem em português.

O sistema operacional faz a verificação com a biometria cadastrada no dispositivo. O app recebe o resultado da tentativa. Os rostos e as impressões digitais ficam sob a responsabilidade do sistema, e qualquer biometria aceita pelo iOS pode liberar essa área do app.

**Fluxo para representar em um diagrama**

```text
Minhas notas → Notas privadas → Verificação de disponibilidade → Autenticação do iOS
                                                                     ├─ Sucesso → Carregar e abrir a lista privada
                                                                     └─ Falha ou cancelamento → Área bloqueada
```

## Sessão privada e ciclo de vida

O aplicativo cobre a interface quando deixa de estar ativo. O diálogo nativo do Face ID pode deixar o app temporariamente no estado `inactive`, por isso esse estado apenas oculta o conteúdo. Nos estados `hidden`, `paused` ou `detached`, o app encerra a sessão e volta à tela inicial. Se havia uma edição privada ainda no editor, o rascunho é descartado e o conteúdo já salvo pode ser acessado após nova autenticação.

O controlador esvazia a lista privada em memória ao bloquear a sessão. Também usa um contador de sessão para descartar resultados atrasados de autenticação e leitura. Por exemplo, se o app for para segundo plano enquanto a lista privada estiver carregando, a resposta daquela leitura perde a validade e a sessão permanece bloqueada.

## Persistência e limite da proteção

O repositório serializa cada lista inteira em JSON e grava uma string por área. As notas comuns ficam na chave `notes_v1`. As privadas ficam na chave `private_notes_v1`. Isso permite recuperar as notas salvas quando o aplicativo é reaberto.

A biometria controla o acesso pela interface. O JSON é armazenado sem criptografia própria do aplicativo, o que permite a leitura do conteúdo a quem já tenha acesso aos dados locais do app. A demonstração deve usar notas fictícias. Uma evolução do trabalho seria criptografar o conteúdo armazenado com gerenciamento de chaves adequado ao iOS.

## Testes e resultados

A análise estática com `flutter analyze --no-pub` terminou sem apontamentos. Os **oito testes automatizados** de `flutter test --no-pub` passaram.

| Tipo de teste | Cobertura |
| --- | --- |
| 6 testes do controlador | Leitura privada condicionada à autenticação, biometria indisponível, respostas atrasadas de autenticação e leitura, operações de notas entre listas separadas, recarga com um novo controlador e preservação da lista quando a gravação falha. |
| 2 testes de interface | Criação, validação, edição e exclusão de nota comum. Navegação privada, bloqueio, nova autenticação e descarte de rascunho ao ir para segundo plano. |

Os testes usam um repositório em memória e autenticação simulada. A demonstração no simulador exercita os diálogos nativos e a persistência do plugin. A leitura de um rosto real pode ser demonstrada em um iPhone físico com Face ID.

## Roteiro de demonstração

Reserve cerca de **3 minutos**. Antes da apresentação, abra o app em um simulador de iPhone com Face ID e habilite **Features > Face ID > Enrolled**. O `README.md` do projeto contém os passos de execução com Flutter e Xcode.

1. Em **Minhas notas**, crie a nota comum **Lista de estudos**. Volte à lista e mostre que ela abre diretamente.
2. Toque em **Notas privadas**. Com o diálogo ativo, selecione **Matching Face** no menu do simulador. Explique que o simulador fornece um resultado controlado para a solicitação nativa.
3. Crie a nota privada **Planejamento da apresentação** e salve. Toque no cadeado para voltar à tela inicial e mostre que a nota privada fica fora da lista comum.
4. Toque em **Notas privadas** e cancele a tentativa. Mostre que a área continua bloqueada.
5. Autentique novamente, abra a nota privada e digite um rascunho sem tocar em **Salvar**. Vá para a tela inicial do iPhone e reabra o aplicativo. Mostre que ele volta a **Minhas notas** e que é preciso autenticar outra vez para reencontrar o conteúdo salvo.
6. Se houver tempo, feche e reabra o app para mostrar a persistência ou tente salvar uma nota vazia para demonstrar a validação.

## Estrutura sugerida para os slides

| Slide | Conteúdo | Tempo aproximado |
| --- | --- | --- |
| 1. Capa | Notas Biométricas, IFES, nome do apresentador e turma. | 30 s |
| 2. Problema e objetivo | Por que separar notas comuns e privadas e o que o projeto demonstra. | 1 min |
| 3. Funcionalidades | CRUD, validação, confirmação de exclusão e listas separadas. | 1 min |
| 4. Tecnologias e arquitetura | Flutter, Dart, controlador, serviços e modelo. | 1 min 30 s |
| 5. Autenticação biométrica | Fluxo com sucesso, falha e cancelamento. | 1 min 30 s |
| 6. Sessão, armazenamento e privacidade | Bloqueio ao sair, JSON local e alcance do controle biométrico. | 1 min 30 s |
| 7. Testes e resultados | Tipos de teste, oito aprovados e o papel do simulador. | 1 min |
| 8. Demonstração | Nota comum, autenticação, nota privada, cancelamento e segundo plano. | 3 min |
| 9. Conclusão | Integração com biometria, controle de sessão e criptografia como possível evolução. | 1 min |

Use capturas reais da tela **Minhas notas**, do editor e da área **Notas privadas** se estiverem disponíveis. O fluxo de autenticação e a relação entre telas, controlador e serviços podem ser apresentados como diagramas simples.

## Prompt para usar no ChatGPT

Anexe este arquivo e envie a mensagem abaixo. A duração de **12 minutos** é uma sugestão que pode ser ajustada.

```text
Use o arquivo anexado como fonte para criar uma apresentação acadêmica em português do Brasil sobre o projeto Notas Biométricas, do IFES. Prepare 9 slides para cerca de 12 minutos, incluindo 3 minutos de demonstração.

Para cada slide, escreva o título, até quatro tópicos curtos para a tela, uma sugestão de visual e as notas de fala do apresentador. Explique termos técnicos na primeira ocorrência. Crie um diagrama simples para mostrar as etapas da autenticação. Inclua um roteiro com ações e resultados esperados para a demonstração e cinco perguntas da banca com respostas curtas.

Explique que o iOS verifica a biometria, que o app restringe o acesso pela interface e que as notas ficam em JSON sem criptografia própria. Relate os oito testes automatizados e deixe claro que eles usam serviços simulados. Trate a criptografia como uma possível evolução.

Use espaços para preencher nome, turma, professor e data. Quando uma imagem depender de captura real do aplicativo, indique a tela que deve ser inserida. Use os fatos e resultados do arquivo como base para os slides.
```

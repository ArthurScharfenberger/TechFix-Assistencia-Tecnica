# Roteiro AS de POO — 8 minutos ao vivo + 4 de perguntas

Arthur: slides 1–4 e 8, cerca de 3 min 30 s. Lucas: slides 5–7 e 9, cerca de 3 min 30 s. Os dois dividem o slide 10. Cada slide tem uma etiqueta com a parte, o tempo e quem fala; as mesmas falas estão nas notas do PowerPoint.

| Tempo | Slides | Bloco do enunciado | Quem |
|---|---|---|---|
| 0:00–1:00 | 1–2 | Problema e regras de negócio | Arthur |
| 1:00–3:00 | 3–5 | Modelagem e arquitetura | Arthur (3–4), Lucas (5) |
| 3:00–5:00 | 6–7 | Demonstração com erro tratado | Lucas |
| 5:00–6:00 | 8 | Um teste explicado | Arthur |
| 6:00–7:00 | 9 | Uma decisão de projeto | Lucas |
| 7:00–8:00 | 10 | O que aprendemos e o que melhoraríamos | Os dois |

## Checklist antes de entrar

- [ ] Repositório clonado e compilado na máquina de apresentação: `git checkout as`, depois `cd backend` e `mvn clean test` (47 testes, BUILD SUCCESS).
- [ ] Terminal aberto em `backend/`, fonte grande, com o comando da demonstração já digitado.
- [ ] Usar um arquivo novo, para começar da OS 1: `dados/demo-as.tsv`. Se já existir de um ensaio, use outro nome.
- [ ] PDF dos slides aberto em tela cheia; PowerPoint com notas, se der para usar o modo apresentador.
- [ ] Editor aberto em `OrdemServico.java`, `PoliticasCobranca.java`, `ServicoOrdens.java`, `ApresentacaoConsole.java` e `ServicoOrdensTest.java`, para as perguntas.
- [ ] Plano B: os prints dos slides 6 e 7 vêm das execuções reais registradas na A14.

Comando da demonstração:

```sh
java -Dfile.encoding=UTF-8 -cp target/classes com.techfix.app.Main dados/demo-as.tsv
```

## Falas por slide

### 01. AS: TechFix Assistência Técnica — Arthur, 10 s

Olá! Eu sou o Arthur Scharfenberger e, junto com o Lucas Oliveira da Silva, vou apresentar o TechFix: o sistema em Java que registra as ordens de serviço de uma assistência técnica de notebooks e desktops.

### 02. O problema e as regras de negócio — Arthur, 50 s

O problema: a assistência precisa abrir uma ordem para um cliente e um equipamento, cobrar o diagnóstico e os serviços extras e concluir o atendimento, sem errar o valor nem pular etapas. São quatro regras. Primeiro, o diagnóstico depende do tipo: R$ 80 para notebook e R$ 60 para desktop. Segundo, o total é o diagnóstico mais os itens, calculado com BigDecimal, e item com valor negativo é recusado. Terceiro, para iniciar o atendimento a ordem precisa de um técnico; uma ordem aberta não pula direto para concluída; e uma ordem concluída não reabre. Quarto, a conclusão é feita pelo serviço: ele só conclui ordem em atendimento, recusa número repetido e salva o registro antes de mudar o status. Cada regra está no domínio ou no serviço, e cada uma tem teste.

### 03. Diagrama de classes do domínio — Arthur, 45 s

Este é o diagrama do domínio, o mesmo do `docs/uml.png`, fiel ao código da tag `as`. Herança: Equipamento é abstrata, e Notebook e Desktop são as subclasses; cada uma sobrescreve `descreverAtendimento` e `gerarRoteiroDiagnostico` com `@Override`. Interface: PoliticaCobranca define `calcularDiagnostico`, e CobrancaNotebook e CobrancaDesktop a implementam. Composição: o losango preenchido mostra que a OrdemServico cria e guarda de zero a muitos ItemServico. Multiplicidades: a ordem tem exatamente um cliente e de zero a um técnico; um cliente pode ter várias ordens.

### 04. POO aplicada ao domínio — Arthur, 45 s

Encapsulamento: os atributos são privados e validados no construtor, e a lista de itens sai com `List.copyOf`, então ninguém altera a ordem por fora. Herança: Notebook e Desktop estendem Equipamento. Polimorfismo: a OrdemServico chama `calcularDiagnostico()` pela interface, e o Java executa a versão do notebook ou do desktop, sem `if` por tipo no cálculo. Interfaces: PoliticaCobranca para o preço e RepositorioOrdens para a persistência. Composição: o construtor de ItemServico é privado; só a ordem cria itens. Cliente e Técnico existem sozinhos, então com eles é associação. E o tipo é decidido em um só lugar: `PoliticasCobranca.para`. Agora o Lucas mostra as camadas.

### 05. Camadas: o Main não tem regras — Lucas, 30 s

Eu sou o Lucas e continuo pela arquitetura. São quatro pacotes: domínio, serviço, repositório e app. A seta quer dizer "importa", e o domínio não importa nenhuma outra camada. O ServicoOrdens depende só da interface RepositorioOrdens e a recebe pelo construtor. O Main não tem regra de negócio: ele escolhe o arquivo, cria o repositório, entrega ao serviço e chama a ApresentacaoConsole. Assim as regras ficam onde podem ser testadas.

### 06. Demonstração ao vivo — Lucas, 75 s

(Rodar o comando no terminal.) O cenário tenta três operações erradas. Cliente sem nome: o construtor de Cliente recusa. Item com valor negativo: o ItemServico recusa. Concluir uma ordem ainda aberta: o serviço recusa. Em cada caso aparece uma mensagem dizendo como corrigir, e o programa continua. Depois vem o atendimento completo: R$ 80 do diagnóstico do notebook mais R$ 40 de limpeza, total de R$ 120, e a OS é salva no arquivo. (Rodar de novo.) Com o mesmo arquivo aparece a OS 2, porque o número vem do histórico salvo. E o `mvn clean test` passa com 47 testes, zero falhas.

### 07. Regra de negócio × erro técnico — Lucas, 45 s

Regra de negócio é quando o domínio recusa uma operação: nome vazio, valor negativo, transição inválida ou número repetido. Essas exceções estendem RegraNegocioException, e quem lança é o domínio ou o serviço. Erro técnico é falha de infraestrutura: não conseguir ler ou gravar o arquivo, ou achar uma linha corrompida. Vira RepositorioException, que guarda a causa original, e quem lança é o repositório. Quem trata as duas é a ApresentacaoConsole, com um try/catch por operação. Por isso o programa não cai, e a gravação atômica mantém o arquivo antigo inteiro se algo falhar.

### 08. Um teste em Arrange–Act–Assert — Arthur, 60 s

Este teste está em ServicoOrdensTest. Arrange: crio o serviço com o repositório em memória e uma ordem número 1, da Ana, com técnico, notebook e um item de R$ 40, ainda aberta. Act: chamo `servico.concluir(ordem)`. Assert: o `assertThrows` confirma a EstadoOrdemException; depois confiro que nada foi salvo e que o status continua ABERTA. Por que importa: impede cobrar e registrar uma ordem que nunca foi atendida, e prova que a falha não deixa registro pela metade. Se alguém apagar a verificação do serviço, o teste fica vermelho.

### 09. Decisão: repositório como interface — Lucas, 60 s

Contexto: as ordens concluídas precisam ficar salvas em arquivo, mas não queríamos testes dependendo do disco nem um serviço preso ao formato TSV. Decisão: criamos a interface RepositorioOrdens no domínio, com salvar e listar, e o ServicoOrdens recebe a implementação pelo construtor. Consequência: nos testes usamos o repositório em memória, ou um que falha de propósito; no Main, o repositório em arquivo. Trocar o armazenamento não muda o serviço. O custo é uma interface a mais e a montagem no Main. Junto com isso, o serviço salva antes de mudar o status: se a gravação falha, a ordem continua em atendimento.

### 10. Aprendizados e melhorias — Arthur 30 s, Lucas 30 s

Arthur: Aprendemos que a regra fica melhor onde o dado nasce: o domínio valida e a apresentação só trata o erro. Na A14 mudamos de propósito a tarifa do notebook para R$ 81, o teste falhou, e restauramos: isso provou que o teste protege de verdade. E as camadas deixaram barata a troca entre memória e arquivo.

Lucas: Melhoraríamos três coisas: entrada interativa no console em vez do cenário fixo; banco de dados no lugar do TSV, que hoje atende uma execução por vez; e ligar o protótipo web, que ainda é independente, ao Java. Obrigado! Ficamos à disposição para perguntas.

## Respostas rápidas para a defesa

Qualquer um dos dois pode ser chamado. Respostas conferidas no código da tag `as`.

| Pergunta | Resposta e onde mostrar |
|---|---|
| O que é um atributo? Mostre um. | Dado que o objeto guarda. `OrdemServico.status` (privado), `Notebook.memoriaRamGb`. |
| Qual o construtor desta classe? | `OrdemServico(int numero, Cliente cliente, Tecnico tecnico, Equipamento equipamento)`: valida número, cliente e equipamento, escolhe a política e começa ABERTA. |
| Superclasses e subclasses? | `Equipamento` (abstrata) → `Notebook`, `Desktop`. Exceções: `RegraNegocioException` → `DadosInvalidosException`, `EstadoOrdemException`, `OrdemDuplicadaException`. |
| Qual a interface e quem implementa? | `PoliticaCobranca` → `CobrancaNotebook`, `CobrancaDesktop`. `RepositorioOrdens` → `RepositorioOrdensEmMemoria`, `RepositorioOrdensEmArquivo`. `RoteiroDiagnostico` → `Equipamento` e suas subclasses. |
| Para que serve `@Override`? | Indica que o método sobrescreve um da superclasse ou da interface; o compilador acusa erro se a assinatura não bater. Ex.: `Notebook.descreverAtendimento`. |
| Onde está a decisão de qual implementação usar? | Cobrança: `PoliticasCobranca.para(equipamento)`, um `switch` pelo tipo. Repositório: no `Main`, que cria `RepositorioOrdensEmArquivo`. |
| Erro técnico × regra de negócio? | Regra: o domínio recusa a operação (`RegraNegocioException`, ex.: item negativo). Técnico: falha ao ler ou gravar arquivo (`RepositorioException`, que estende `UncheckedIOException`). |
| Quem lança e quem trata? | Domínio lança dados inválidos e transições inválidas; serviço lança conclusão fora de atendimento e duplicidade; repositório lança `RepositorioException`. `ApresentacaoConsole.tentar` trata as duas famílias. |
| O que esse teste verifica? | Slide 8: a exceção, que nada foi salvo e que o status não mudou. |
| Execute o cenário ponta a ponta. | Comando do checklist acima. |
| Por que o `Main` não tem regras? | Regra no `Main` não é testável nem reaproveitável; ele só monta as dependências. As regras ficam no domínio e no serviço, cobertas por testes. |
| Agregação × composição aqui? | Composição: `OrdemServico` cria e controla seus `ItemServico` (construtor privado, não existem fora da ordem). Associação: `Cliente` e `Tecnico` existem por conta própria e só são referenciados pela ordem. |
| Por que `BigDecimal`? | Dinheiro exato; `double` gera erros de arredondamento. |
| Por que salvar antes de concluir? | Se a gravação falhar, a ordem continua EM_ATENDIMENTO e não fica concluída sem registro (teste `falhaAoSalvarNaoConcluiOrdemEPropagaAMesmaExcecao`). |

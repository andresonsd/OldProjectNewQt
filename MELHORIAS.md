# Checklist de Análise e Melhorias — `ApsAnalise`

Documento de acompanhamento para a renovação do projeto `OldProjectNewQt`.

---

## 1. Bugs e Problemas de Corretude

- [x] **QuickSort conta comparações errado** (`sort.cpp`)
  - `comparaQuick++` está fora dos loops `while (vet[i] < pivo)` e `while (vet[j] > pivo)`, incrementando apenas 1 vez por chamada recursiva.
  - Mover a contagem para dentro dos loops de comparação para refletir o esforço real do algoritmo nos gráficos e na tabela.

- [x] **Semente aleatória `srand(time(NULL))` chamada repetidamente** (`sort.cpp`)
  - `time(NULL)` tem resolução de 1 segundo; nos loops de 100 iterações dos gráficos, todos os vetores acabam recebendo praticamente a mesma sequência.
  - Substituir por inicialização única ou usar `<random>` (`std::mt19937`).

- [x] **Unidade de tempo incorreta (`Tempo(us)` vs `/ 100`)** (`mainwindow.cpp`, `mainwindow.ui`)
  - `QElapsedTimer::nsecsElapsed()` retorna **nanossegundos**. Dividir por `1000` (não `100`) para exibir em microssegundos (`us`).
  - Evitar truncamento com `static_cast<int>` em valores grandes (usar `qint64`/`long long` ou `QString::number`).

- [ ] **`preencherTabelaComparacao()` não salva os tempos medidos** (`mainwindow.cpp`)
  - A variável local `tempo` recebe `t.nsecsElapsed()`, mas nunca é atribuída a `sort->tempoCocktail`, `sort->tempoSelection`, etc.
  - Ao acionar *"Comparação Completa (Tab+Graf)"*, a UI exibe `0` ou valores antigos.

- [ ] **Comparação gráfica injusta entre algoritmos** (`mainwindow.cpp`)
  - `on_actionGraficoComparativo_triggered()` gera um vetor diferente (`tempSort.posicoes(tam)`) para cada algoritmo.
  - Gerar um único conjunto de vetores por tamanho e executar todos os algoritmos sobre cópias dos mesmos dados.
  - Evitar instanciar `SORT tempSort;` (com `vetPontos[10000]`) na stack a cada iteração.

- [ ] **Feedback ausente quando o vetor está vazio** (`mainwindow.cpp`)
  - `executeSort()` e `on_actionCompararTodos_triggered()` retornam em silêncio (o `QMessageBox::warning` está comentado).
  - Reativar/padronizar o aviso para o usuário.

- [ ] **Legenda fica visível após o gráfico comparativo** (`mainwindow.cpp`)
  - `showGraph()` não esconde a legenda (`ui->customPlot->legend->setVisible(false)`) nem limpa o nome ao exibir um gráfico individual depois do comparativo.

---

## 2. Arquitetura e Qualidade de Código

- [ ] **Eliminar duplicação dos `if / else if` para os 7 algoritmos** (`mainwindow.cpp`)
  - A mesma seleção manual aparece em `executeSort`, `on_actionCompararTodos_triggered`, `on_actionGraficoComparativo_triggered` e `preencherTabelaComparacao`.
  - Centralizar os algoritmos em uma lista/tabela de metadados (nome, função, cor, contadores).

- [ ] **Declarar C++17 explicitamente** (`ApsAnalise.pro`)
  - `mainwindow.cpp` usa *structured bindings* (`auto& [name, elements]`), mas `ApsAnalise.pro` não possui `CONFIG += c++17`.

- [ ] **Portabilidade dos tipos de contadores/tempo** (`sort.h`)
  - `nsecsElapsed()` retorna `qint64` (`long long`). Trocar `long` por `qint64`/`long long` para evitar overflow em plataformas LLP64 (Windows 64-bit).

- [ ] **Layout responsivo e nomes semânticos na UI** (`mainwindow.ui`)
  - Substituir posicionamento absoluto (`geometry`) por layouts do Qt (`QGridLayout`, `QHBoxLayout`, `QVBoxLayout`).
  - Remover `maximumSize` (900×600) do `.ui` para permitir redimensionamento real.
  - Renomear labels genéricos (`label_19`..`label_31`) para nomes descritivos (`bubbleCompare`, `mergeTime`, etc.).

---

## 3. Repositório, Build e Organização

- [ ] **Remover binário `ApsAnalise` do rastreamento do Git**
  - O executável compilado (~8,3 MB) está versionado no repositório.
  - Atualizar `.gitignore` para ignorar `ApsAnalise` e revisar se `.vscode/` deve ser ignorado ou versionado.

- [ ] **Padronizar build *out-of-source*** (`execute.sh` / `.vscode`)
  - Atualmente os `.o`, `moc_*.cpp`, `ui_mainwindow.h` e `Makefile` são gerados na raiz do projeto.
  - Opcional: migrar de `qmake` para `CMake` (padrão Qt 6).

---

## 4. Configuração do VS Code (Concluído)

- [x] Configurar tarefas de build, qmake, clean, rebuild e run em `.vscode/tasks.json`.
- [x] Ajustar `.vscode/launch.json` (`externalConsole: false`, Play/F5 com build automático).

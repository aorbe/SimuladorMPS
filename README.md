# Simulador MPS

O **Simulador MPS (Modular Production System)** é uma ferramenta educacional desenvolvida para simular a operação de uma planta didática de manufatura modular (da linha Festo). O software permite que alunos pratiquem a programação de CLPs utilizando o padrão **IEC 61131-3** de forma remota e virtual.

## 📋 Sobre o Projeto
Este simulador foi criado para suprir a necessidade de aulas práticas em cursos de Automação Industrial, sendo utilizado na Faculdade SENAI Mariano Ferraz, especialmente durante o período de ensino remoto. Ele emula o comportamento de 4 estações sequenciais: distribuição, teste, processamento e armazenamento.

### Principais Características
* **Simulação de Planta Industrial:** Visualização animada de atuadores, sensores e movimentação de peças.
* **Interface Modbus/TCP:** O software atua como um servidor Modbus, permitindo a conexão com ambientes de programação de CLP para leitura de sensores e escrita de comandos.
* **Leveza:** Interface simplificada, projetada para consumir poucos recursos computacionais.
* **Monitoramento:** Indicadores visuais em tempo real para o status de cada *tag* (sensor ou atuador).

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** C# (.NET)
* **IDE:** Microsoft Visual Studio Community
* **Protocolo:** Modbus/TCP

## ⚙️ Funcionalidades do Simulador
* **Controle de Pressão:** Ajuste de pressão do ar (influencia a velocidade das animações e o sinal do pressostato).
* **Gestão de Peças:** Comandos dedicados para inserir e remover peças no sistema.
* **Visualização:** Dividida em duas telas, cobrindo as estações 1 & 2 e as estações 3 & 4.

## 🔗 Mapeamento Modbus (Resumo)
O simulador utiliza os seguintes registradores para comunicação:

| Endereço | Descrição dos Sinais |
| :--- | :--- |
| **40001** | Sensores (Pressostato, Magazines, Atuadores Estação 1; Sensores da Estação 2) |
| **40002** | Sensor de altura da peça (Estação 2) |
| **40003** | Sensores de presença e posição (Estações 3 e 4) |
| **40015** | Comandos de Atuadores (Estação 1 e 2) |
| **40016** | Comandos de Atuadores (Estação 3 e 4) |

*(Para detalhes completos sobre bits e tags, consulte o relatório técnico ou a tela de créditos no software).*

## 🚀 Como Utilizar
1. **Compilação:** Abra o projeto no Visual Studio Community.
2. **Execução:** Ao iniciar, utilize a tela principal para definir a pressão de operação e abrir as janelas de simulação das estações.
3. **Conexão:** Configure seu software de programação CLP para comunicar-se via Modbus/TCP (porta 502) com a máquina onde o simulador está rodando.
4. **Programação:** Desenvolva sua lógica para controlar as saídas (atuadores) com base nas entradas (sensores) mapeadas.

## 📜 Referências
* **JOHN, K. H.; TIEGELKAMP, M.** *IEC 61131-3: Programming Industrial Automation Systems.*
* **Festo:** [Linha de produtos MPS](https://www.festo.com/br/pt/e/educacao-id_3776/)

---
*Desenvolvido por: André Luis dos Santos (SENAI)*

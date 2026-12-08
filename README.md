# Automação de Lançamento de Afastamentos — Draserv Sul

Automação desenvolvida em Python para realizar o lançamento de atestados e afastamentos de funcionários no sistema Draserv Sul, utilizando informações armazenadas no Google Sheets.

O processo utiliza Selenium para navegar pelo sistema, localizar o colaborador, preencher os dados do afastamento, confirmar o lançamento e atualizar o status na planilha.

Também realiza a organização dos arquivos de atestado, criando uma cópia de backup e movendo o documento original para a pasta de processados.

## Funcionalidades

- Integração com Google Sheets por meio da biblioteca gspread.
- Leitura automática dos registros de afastamento.
- Identificação de funcionários por matrícula ou nome.
- Acesso automatizado ao sistema Draserv Sul.
- Pesquisa e abertura da tela de afastamento do colaborador.
- Preenchimento automático dos campos do afastamento.
- Registro de data, quantidade de dias, CID, motivo e observação.
- Preenchimento automático do campo "Informado por".
- Confirmação do lançamento no sistema.
- Atualização automática do status na planilha.
- Localização do arquivo de atestado correspondente à matrícula e à data.
- Cópia do documento para backup.
- Movimentação do documento para a pasta de processados.
- Tratamento de erros e novas tentativas em operações sujeitas a atualizações da página.

## Tecnologias utilizadas

- **Python:** linguagem principal.
- **Selenium:** automação da interface web.
- **gspread:** integração com Google Sheets.
- **Chrome WebDriver:** controle do navegador.
- **OS e Shutil:** gerenciamento, cópia e movimentação de arquivos.
- **Regex (re):** identificação e normalização de nomes de arquivos.
- **Datetime:** tratamento e formatação de datas.

## Estrutura do projeto

```text
AUTOMACAO_AFASTAMENTOS/
│
├── automacao_afastamentos.py
│
├── credenciais/
│   └── service_account.json
│
├── atestados/
│   ├── arquivo_01.pdf
│   └── arquivo_02.pdf
│
├── processados/
│
├── backup/
│
└── README.md
```

Os nomes e caminhos das pastas devem ser ajustados conforme as configurações do ambiente de execução.

## Integração com Google Sheets

O sistema acessa uma planilha do Google Sheets utilizando uma conta de serviço.

A aba configurada no código é:

```text
DEZEMBRO2026
```

O processamento começa na quinta linha da planilha.

### Organização das colunas

| Coluna | Informação |
|---|---|
| A | STATUS |
| C | Matrícula |
| D | Nome |
| E | Data do afastamento |
| F | Dias de afastamento |
| G | CID |
| H | Observação |
| I | Motivo do afastamento |

O sistema utiliza os seguintes critérios:

- Registros com status `OK` são ignorados.
- Registros com status `*` são ignorados.
- Registros com status preenchido são ignorados.
- Somente registros com status vazio e matrícula informada são processados.

Após a confirmação do lançamento no sistema, o status da linha é atualizado para `OK`.

## Processo de execução

### 1. Conexão com a planilha

O programa autentica na conta de serviço do Google e acessa a planilha e a aba configuradas.

### 2. Login no sistema

O Selenium abre o navegador Chrome e acessa o sistema Draserv Sul.

### 3. Localização do funcionário

O programa realiza a pesquisa utilizando:

- Matrícula, quando disponível e com mais de três caracteres.
- Nome, quando a matrícula possui três caracteres ou menos.

Após localizar o funcionário, abre a opção de afastamento.

### 4. Preenchimento dos dados

O sistema preenche os seguintes campos:

- Data do Afastamento.
- Dias de Afastamento.
- CID.
- Motivo do Afastamento.
- Informado por.
- Observação.

Campos sem informação são ignorados.

### 5. Confirmação do lançamento

O programa aciona o botão de confirmação e aguarda a mensagem de sucesso do sistema.

Somente depois de identificar a confirmação, atualiza o status da planilha para `OK`.

### 6. Organização dos arquivos

Após o lançamento confirmado, o programa procura o arquivo de atestado correspondente.

A identificação considera:

- Matrícula no início do nome do arquivo.
- Data do afastamento no final do nome do arquivo.

Quando encontra exatamente um arquivo correspondente:

1. Cria as pastas de backup e processados, caso não existam.
2. Copia o arquivo original para o backup.
3. Move o arquivo original para a pasta de processados.

Caso não encontre o arquivo ou encontre mais de um correspondente, apresenta um aviso e não realiza a movimentação.

## Configurações

Os principais parâmetros estão definidos no início do código:

| Configuração | Descrição |
|---|---|
| `URL_LOGIN` | Endereço de acesso ao sistema |
| `URL_COLABORADOR` | Página de pesquisa de colaboradores |
| `LINK_PLANILHA` | Endereço da planilha Google |
| `ARQUIVO_JSON` | Arquivo de autenticação da conta de serviço |
| `ABA` | Nome da aba utilizada |
| `INFORMADO_POR` | Responsável informado no lançamento |
| `PASTA_ATESTADOS` | Diretório de origem dos documentos |
| `PASTA_PROCESSADOS` | Diretório dos documentos processados |
| `PASTA_BACKUP` | Diretório de cópias de segurança |
| `TEMPO_ESPERA` | Tempo máximo de espera dos elementos |
| `MAX_TENTATIVAS_PESQUISA` | Número máximo de tentativas de pesquisa |

## Instalação

### 1. Instalar o Python

Instale uma versão compatível do Python.

### 2. Instalar as dependências

Execute no terminal:

```bash
pip install gspread selenium
```

### 3. Configurar o Google Sheets

- Criar ou utilizar uma conta de serviço no Google Cloud.
- Baixar o arquivo JSON de autenticação.
- Compartilhar a planilha com o e-mail da conta de serviço.
- Configurar o caminho do arquivo JSON no código.

### 4. Configurar o ambiente

Ajustar os caminhos das pastas de origem, backup e processados.

Também é necessário configurar as credenciais de acesso ao sistema de forma segura, sem armazená-las diretamente no código.

## Como executar

Abra o terminal na pasta do projeto e execute:

```bash
python automacao_afastamentos.py
```

O navegador Chrome será iniciado automaticamente e o processamento começará após a autenticação.

## Tratamento de erros

O código possui mecanismos para lidar com:

- Elementos atualizados durante a navegação.
- Elementos não encontrados.
- Tempo esgotado durante pesquisas.
- Falhas ao abrir a tela de afastamento.
- Instabilidade dos campos de preenchimento.
- Falhas na confirmação do lançamento.
- Arquivos de atestado não encontrados.
- Mais de um arquivo correspondente à mesma matrícula e data.

O programa também apresenta mensagens no terminal para acompanhar o processamento.

## Segurança e privacidade

Este projeto trabalha com informações pessoais e documentos médicos de funcionários.

Cuidados necessários:

- Não publicar credenciais de acesso ao sistema.
- Não publicar arquivos JSON de autenticação.
- Não disponibilizar planilhas reais de funcionários.
- Não publicar atestados ou documentos médicos.
- Utilizar variáveis de ambiente para armazenar usuário e senha.
- Manter os documentos em diretórios protegidos.
- Restringir o acesso às informações conforme as permissões da organização.

## Observações importantes

- O lançamento depende da disponibilidade do sistema Draserv Sul.
- A estrutura da página pode mudar e exigir ajustes nos seletores Selenium.
- A atualização do status acontece somente após a confirmação de sucesso identificada pelo código.
- A organização dos arquivos é executada depois da confirmação e da atualização do status.
- Se a movimentação do arquivo falhar, o lançamento no sistema e o status da planilha podem já ter sido concluídos.

---

**Projeto:** Automação de Lançamento de Afastamentos

**Linguagem:** Python

**Integrações:** Google Sheets e Draserv Sul

**Automação:** Selenium

**Objetivo:** Automatizar o registro de afastamentos e a organização dos respectivos documentos.

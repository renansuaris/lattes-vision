# LattesVision

O LattesVision é um protótipo acadêmico para consultar e explorar informações públicas de Currículos Lattes. Ele organiza indicadores de produção acadêmica em painéis individuais e de grupo, com filtros por período, detalhes dos registros e exportação CSV.

O sistema está em avaliação com pessoas que trabalham com gestão ou acompanhamento de programas de pós-graduação. Os dados apresentados servem para apoiar a análise; o LattesVision não envia informações para a Plataforma Sucupira.

## Avaliação com usuários

O objetivo da sessão é observar como você usa o sistema e entender o que funciona, o que causa dúvida e o que poderia melhorar. Não há respostas certas ou erradas. Use IDs Lattes de currículos públicos que você tenha escolhido para a avaliação.

### Roteiro sugerido

1. **Análise individual:** informe um ID Lattes com 16 dígitos e selecione **Analisar**. Aguarde o processamento; a primeira consulta pode levar alguns minutos.
2. Explore os indicadores, gráficos e informações de produção. Abra detalhes clicando em cards, categorias ou pontos dos gráficos quando houver interação disponível.
3. Altere o período e observe como os indicadores e os registros detalhados mudam. Experimente também exportar os dados em CSV.
4. **Análise de grupo:** volte à tela inicial e informe dois ou mais IDs, separados por espaço, vírgula, ponto e vírgula ou quebra de linha. Selecione **Analisar** e aguarde a consulta dos currículos.
5. Explore os totais, gráficos, ranking e lista de integrantes. Abra o painel individual de uma pessoa e teste os filtros e a exportação também nessa visão.

Durante a avaliação, conte ao pesquisador o que você está tentando fazer, o que espera encontrar e qualquer dúvida, erro ou informação difícil de interpretar. Ao final, comente quais partes seriam úteis no seu trabalho e o que você mudaria.

## Executar localmente

### Pré-requisitos

- Git
- Docker com Docker Compose
- JDK 17
- Node.js 22.18 ou superior na linha 22, ou 24.11 ou superior
- Conexão com a internet durante a instalação das dependências e para consultar os currículos

O backend usa Playwright e Chromium para consultar os currículos Lattes.

### 1. Clonar o repositório

```bash
git clone https://github.com/renansuaris/lattes-vision.git
cd lattes-vision
```

### 2. Iniciar o banco de dados

Em um terminal, dentro da pasta `backend`:

```bash
docker compose up -d
```

O Compose inicia um PostgreSQL local na porta `5432`. A configuração de desenvolvimento do backend usa o banco `lattes_db` com usuário e senha `admin`.

### 3. Iniciar o backend

Em outro terminal, dentro de `backend`:

```bash
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`. O backend fica disponível em `http://localhost:8080`. Na primeira inicialização, a base Qualis pode levar um tempo para ser importada.

### 4. Iniciar o frontend

Em outro terminal, a partir da raiz do repositório:

```bash
cd frontend
npm install
npm run dev
```

Abra o endereço exibido pelo Vite, normalmente `http://localhost:5173`. Mantenha os terminais do banco, backend e frontend abertos durante a avaliação.

Para encerrar, pare o backend e o frontend com `Ctrl+C`. O banco pode ser parado a partir da pasta `backend` com:

```bash
docker compose stop
```

Na próxima sessão, inicie-o novamente com `docker compose start`.

## Observações

- Cada ID deve conter exatamente 16 dígitos. Para grupos, IDs repetidos são considerados uma única vez.
- O sistema consulta os currículos ao iniciar a análise. O tempo depende da disponibilidade do Lattes e da quantidade de IDs; grupos são processados sequencialmente.
- Os dados consultados ficam no PostgreSQL local desta instalação e são reaproveitados em consultas futuras. Não compartilhe o banco local com outras pessoas.
- A porta `5432` precisa estar livre para o PostgreSQL, `8080` para o backend e `5173` para o frontend. Se alguma estiver ocupada, encerre o serviço que a utiliza antes de iniciar o LattesVision.
- A planilha Qualis oficial usada pelo sistema está em `backend/data/qualis/raw/qualis_periodicos_2021_2024_oficial.xlsx`.

## Tecnologias

- Backend: Java 17, Spring Boot, Spring Data JPA e Playwright
- Banco de dados: PostgreSQL 16
- Frontend: Vue 3, TypeScript, Vite e Apache ECharts

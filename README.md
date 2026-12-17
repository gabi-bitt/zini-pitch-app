# ZINI

**Plataforma de compartilhamento de veículos elétricos**

A ZINI é um protótipo de aplicativo de carsharing elétrico desenvolvido por estudantes do Centro Universitário de Brasília (CEUB) para a competição **Sebrae Supernova**.

O projeto propõe uma solução de mobilidade urbana compartilhada, permitindo que usuários localizem veículos elétricos disponíveis, planejem trajetos, estimem custos e simulem todo o processo de utilização e devolução de um veículo.

A aplicação foi desenvolvida para demonstrar a proposta por meio de uma experiência interativa, contemplando funcionalidades de localização, cálculo de rotas, precificação e gerenciamento simulado de viagens.

## Funcionalidades

- **Mapa de estações:** visualização da localização das estações e dos veículos disponíveis.
- **Planejamento de rotas:** pesquisa de destinos e cálculo de distância e duração estimadas.
- **Estimativa de preços:** cálculo automático do custo da viagem com base no tempo e na distância percorrida.
- **Utilização de veículos:** simulação do desbloqueio, início e acompanhamento de viagens.
- **Verificação de habilitação:** fluxo demonstrativo de validação da CNH.
- **Gerenciamento de bateria:** acompanhamento do nível de carga e estimativa de autonomia.
- **Pagamento:** simulação do cadastro de cartão e processamento de pagamento.
- **Finalização de viagens:** escolha da estação de devolução e geração de recibo com o valor da utilização.

## Modelo de precificação

O modelo de cobrança proposto considera dois critérios:

| Critério | Valor |
|---|---:|
| Quilômetro percorrido | R$ 1,80 |
| Minuto de utilização | R$ 0,36 |
| Taxa de desbloqueio | Sem cobrança |

O valor é calculado proporcionalmente à distância percorrida e ao tempo de utilização. O cronômetro permanece ativo durante eventuais paradas.

## Tecnologias utilizadas

- JavaScript
- Node.js
- Vite
- HTML5
- CSS3

## Execução local

**Pré-requisitos:** Node.js 18 ou superior.

Clone o repositório:

```bash
git clone https://github.com/gabi-bitt/zini-pitch-app.git
```

Acesse o diretório do projeto:

```bash
cd zini-pitch-app
```

Instale as dependências:

```bash
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento. |
| `npm test` | Executa os testes de precificação e regras de negócio. |
| `npm run build` | Gera a versão de produção na pasta `dist/`. |
| `npm run preview` | Executa uma prévia da versão de produção. |

## Integração com serviços de mapas

A ZINI utiliza serviços do OpenStreetMap para pesquisa de localidades e OSRM para cálculo de rotas.

Também oferece integração opcional com a Google Maps Platform, por meio das APIs Places e Routes, permitindo utilizar dados de localização e estimativas de trajetos com informações de trânsito.

Para habilitar a integração, configure a variável `VITE_GOOGLE_MAPS_API_KEY` em um arquivo `.env.local`, utilizando como referência o arquivo `.env.example`.

## Limitações do protótipo

A ZINI foi desenvolvida exclusivamente para fins acadêmicos e demonstrativos, no contexto da competição Sebrae Supernova. Portanto, não constitui um serviço comercial em operação.

As seguintes funcionalidades são simuladas:

- Validação de CNH.
- Cadastro e processamento de pagamentos.
- Desbloqueio e controle dos veículos.
- Monitoramento de bateria e autonomia.

As coordenadas das estações são aproximadas. Algumas rotas utilizam referências predefinidas para demonstração, enquanto outras dependem de serviços externos. Os valores apresentados são estimativas.

## Contexto do projeto

A ZINI foi desenvolvida por estudantes do Centro Universitário de Brasília (CEUB) para a competição **Sebrae Supernova**, que incentiva o desenvolvimento de ideias inovadoras e soluções empreendedoras.

O projeto explora o potencial da mobilidade elétrica compartilhada como alternativa para o deslocamento urbano, reunindo tecnologia, sustentabilidade e praticidade em uma única aplicação.

---

**ZINI | Mobilidade elétrica compartilhada.**

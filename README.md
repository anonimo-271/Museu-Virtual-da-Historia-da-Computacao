# Museu Virtual da História da Computação

Um portal web interativo que apresenta marcos históricos da computação por meio de um ambiente 3D imersivo, acessível diretamente pelo navegador — sem instalações.

## Sobre o Projeto

O MVHC (Museu Virtual da História da Computação) combina uma landing page informativa com uma experiência 3D construída em Unity e exportada para WebGL. O visitante acessa o museu pelo navegador e navega por um cenário virtual que retrata a evolução dos computadores ao longo do tempo.

A proposta surgiu das limitações dos museus físicos tradicionais: custo de acesso, restrições geográficas e baixa interatividade. O formato virtual resolve esses problemas ao tornar o conteúdo acessível a qualquer pessoa com um navegador.

## Funcionalidades

- Ambiente 3D navegável em tempo real via WebGL
- Sistema de autenticação com e-mail e senha (Firebase Auth)
- Criação de conta e recuperação de senha
- Seção de feedbacks dos visitantes (Firestore)
- Interface responsiva para desktop e mobile
- Painel administrativo para gestão de conteúdo

## Stack Tecnológico

| Camada | Tecnologias |
|---|---|
| Ambiente 3D | Unity + WebGL + C# |
| Front-end | HTML5, CSS3, JavaScript |
| Backend / Auth | Firebase Authentication + Firestore |
| Hospedagem | GitHub Pages |

## Estrutura do Projeto

```
├── index.html       # Landing page principal
├── admin.html       # Painel administrativo
├── script.js        # Lógica do front-end e integração Firebase
└── style.css        # Estilos globais
```

## Como Executar

Por usar módulos ES e Firebase via CDN, o projeto precisa ser servido por um servidor HTTP (não funciona abrindo o arquivo diretamente no navegador).

```bash
# Usando o servidor embutido do Python
python -m http.server 8080

# Ou com o Live Server do VS Code
```

Acesse `http://localhost:8080` no navegador.

## Demonstração

O museu está publicado e acessível em: [GitHub Pages](https://anonimo-271.github.io/Museu-Virtual-da-Historia-da-Computacao)
